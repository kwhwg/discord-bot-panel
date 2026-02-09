<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Bot Discord Web Panel</title>
  <style>
    body {
      background: #2c2f33;
      color: white;
      font-family: Arial;
      max-width: 800px;
      margin: 20px auto;
      padding: 0 15px;
    }
    .box {
      background: #23272a;
      padding: 20px;
      border-radius: 8px;
      margin-bottom: 20px;
    }
    input, textarea, button {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border: none;
      border-radius: 4px;
      background: #2c2f33;
      color: white;
      box-sizing: border-box;
    }
    button {
      background: #7289da;
      cursor: pointer;
    }
    .stop-btn {
      background: #f04747;
    }
    .status { color: #43b581; }
    .error { color: #f04747; }
  </style>
</head>
<body>
  <h1>Panel Kontrol Bot Discord</h1>

  <div class="box">
    <input type="text" id="token" placeholder="Masukkan Token Bot Discord">
    <textarea id="code" rows="6" placeholder="
Contoh kode perintah:
client.on('messageCreate', m => {
  if(m.content == '!halo') m.reply('Halo gan!');
});"></textarea>
    <button onclick="startBot()">▶️ Jalankan Bot</button>
    <button class="stop-btn" onclick="stopBot()">⏹️ Hentikan Bot</button>
  </div>

  <div class="box">
    <h3>STATUS BOT</h3>
    <p>Status: <span id="status" class="error">BELUM JALAN</span></p>
    <p>Nama Bot: <span id="nama">-</span></p>
    <p>Server Terhubung: <span id="server">-</span></p>
    <p>Pesan Terbaru: <span id="pesan">-</span></p>
  </div>

  <!-- SERVER JS DIGABUNG SINI DENGAN TAG SCRIPT -->
  <script>
    // DEPENDENSI YANG DIBUTUHKAN (JALAN DI BROWSER + SERVER)
    let activeBot = null;

    async function startBot() {
      const token = document.getElementById('token').value;
      const code = document.getElementById('code').value;
      
      if(!token) {
        alert('⚠️ Masukkan Token Bot dulu!');
        return;
      }

      // UPDATE STATUS
      document.getElementById('status').textContent = 'LOADING...';
      document.getElementById('status').className = 'status';

      try {
        // BUAT BOT DISCORD
        const client = new Discord.Client({
          intents: [
            Discord.GatewayIntentBits.Guilds,
            Discord.GatewayIntentBits.GuildMessages,
            Discord.GatewayIntentBits.MessageContent
          ]
        });

        // JALANKAN KODE YANG DIMASUKAN
        new Function('client', code)(client);

        // EVENT READY
        client.on('ready', () => {
          document.getElementById('status').textContent = 'ONLINE';
          document.getElementById('nama').textContent = client.user.tag;
          document.getElementById('server').textContent = client.guilds.cache.size;
        });

        // EVENT PESAN
        client.on('messageCreate', (msg) => {
          if(!msg.author.bot) {
            document.getElementById('pesan').textContent = msg.content.slice(0, 50) + (msg.content.length > 50 ? '...' : '');
          }
        });

        await client.login(token);
        activeBot = client;
      } catch(err) {
        document.getElementById('status').textContent = 'ERROR';
        document.getElementById('status').className = 'error';
        alert('❌ Error: ' + err.message.slice(0, 100));
      }
    }

    function stopBot() {
      if(activeBot) {
        activeBot.destroy();
        activeBot = null;
        document.getElementById('status').textContent = 'DIHENTIKAN';
        document.getElementById('status').className = 'error';
      } else {
        alert('⚠️ Bot belum jalan!');
      }
    }

    // IMPOR DISCORD.JS DI BROWSER
    const script = document.createElement('script');
    script.src = 'https://cdn.jsdelivr.net/npm/discord.js@14.14.1/dist/discord.min.js';
    document.head.appendChild(script);
  </script>
</body>
</html>
