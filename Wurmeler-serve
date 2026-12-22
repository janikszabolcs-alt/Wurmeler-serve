const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: '*' } });

app.get('/health', (req, res) => res.status(200).send('ok'));

const rooms = {};
const WIDTH = 600;
const HEIGHT = 400;
const ALLOWED_ROLES = new Set(['KILLER', 'SPEEDER', 'FLIER', 'WRAPER']);

function sanitizeName(name) {
  return String(name || 'Hráč').trim().slice(0, 16) || 'Hráč';
}

function sanitizeColor(color) {
  return /^#[0-9a-fA-F]{6}$/.test(String(color)) ? color : '#33ff33';
}

function spawnWorm(index, total) {
  const angle = ((Math.PI * 2) / Math.max(total, 1)) * index;
  return {
    x: WIDTH / 2 + Math.cos(angle) * 140,
    y: HEIGHT / 2 + Math.sin(angle) * 110,
    angle: angle + Math.PI,
    alive: true,
    energy: 100,
    turn: 0,
    ability: false,
    history: []
  };
}

function startGameLoop(roomCode) {
  const room = rooms[roomCode];
  if (!room) return;
  clearInterval(room.loop);

  const ids = Object.keys(room.players);
  ids.forEach((id, i) => {
    Object.assign(room.players[id], spawnWorm(i, ids.length));
  });

  room.state = 'playing';
  io.to(roomCode).emit('gameStart', room.players);

  room.loop = setInterval(() => {
    let aliveCount = 0;
    let lastAlive = null;

    for (const id of ids) {
      const p = room.players[id];
      if (!p || !p.alive) continue;

      p.angle += p.turn * 0.08;
      let speed = 2.4;
      if (p.role === 'SPEEDER' && p.ability && p.energy > 0) {
        speed *= 1.8;
        p.energy = Math.max(0, p.energy - 2);
      } else if (p.energy < 100) {
        p.energy = Math.min(100, p.energy + 0.3);
      }

      p.x += Math.cos(p.angle) * speed;
      p.y += Math.sin(p.angle) * speed;

      if (p.role === 'WRAPER') {
        if (p.x < 0) p.x = WIDTH;
        if (p.x > WIDTH) p.x = 0;
        if (p.y < 0) p.y = HEIGHT;
        if (p.y > HEIGHT) p.y = 0;
      } else if (p.x < 0 || p.x > WIDTH || p.y < 0 || p.y > HEIGHT) {
        p.alive = false;
      }

      const flying = p.role === 'FLIER' && p.ability && p.energy > 0;
      if (flying) p.energy = Math.max(0, p.energy - 2.5);

      if (!flying && p.alive) {
        for (const otherId of ids) {
          const other = room.players[otherId];
          if (!other) continue;
          const hist = other.history;
          const limit = otherId === id ? hist.length - 12 : hist.length;
          for (let i = 0; i < limit; i++) {
            if (Math.hypot(p.x - hist[i].x, p.y - hist[i].y) < 4) {
              p.alive = false;
              break;
            }
          }
          if (!p.alive) break;
        }
      }

      if (p.alive) {
        p.history.push({ x: Math.round(p.x), y: Math.round(p.y) });
        if (p.history.length > 400) p.history.shift();
        aliveCount++;
        lastAlive = p.name;
      }
    }

    io.to(roomCode).emit('tick', room.players);

    if (aliveCount <= 1 && ids.length > 1) {
      clearInterval(room.loop);
      room.loop = null;
      room.state = 'lobby';
      io.to(roomCode).emit('gameOver', { winner: lastAlive || 'Remíza' });
    }
  }, 1000 / 30);
}

io.on('connection', (socket) => {
  socket.on('joinRoom', ({ roomCode, name, color, role } = {}) => {
    const code = String(roomCode || '').trim().toUpperCase().slice(0, 10);
    if (!code) return socket.emit('errorMsg', 'Zadaj kód miestnosti.');

    if (!rooms[code]) rooms[code] = { players: {}, state: 'lobby', loop: null };
    const room = rooms[code];

    if (Object.keys(room.players).length >= 8) {
      return socket.emit('errorMsg', 'Miestnosť je plná (max 8 hráčov).');
    }

    socket.join(code);
    socket.data.roomCode = code;
    room.players[socket.id] = {
      id: socket.id,
      name: sanitizeName(name),
      color: sanitizeColor(color),
      role: ALLOWED_ROLES.has(role) ? role : 'KILLER',
      alive: true,
      history: []
    };
    io.to(code).emit('lobbyUpdate', room.players);
  });

  socket.on('startGame', () => {
    const code = socket.data.roomCode;
    const room = rooms[code];
    if (room && room.state === 'lobby' && Object.keys(room.players).length >= 2) {
      startGameLoop(code);
    }
  });

  socket.on('input', ({ turn, ability } = {}) => {
    const code = socket.data.roomCode;
    const p = rooms[code]?.players[socket.id];
    if (p) {
      p.turn = turn === -1 || turn === 1 ? turn : 0;
      p.ability = Boolean(ability);
    }
  });

  socket.on('disconnect', () => {
    const code = socket.data.roomCode;
    const room = rooms[code];
    if (!room) return;
    delete room.players[socket.id];
    if (Object.keys(room.players).length === 0) {
      clearInterval(room.loop);
      delete rooms[code];
    } else {
      io.to(code).emit('lobbyUpdate', room.players);
    }
  });
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => console.log(`Server beží na porte ${PORT}`));
