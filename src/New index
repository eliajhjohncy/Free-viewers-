
require("dotenv").config();

const {
  Client,
  GatewayIntentBits,
  REST,
  Routes,
  SlashCommandBuilder,
  PermissionFlagsBits,
  EmbedBuilder,
} = require("discord.js");

const fs = require("fs");

const client = new Client({
  intents: [GatewayIntentBits.Guilds],
});

const DATA_FILE = "./data.json";

const data = fs.existsSync(DATA_FILE)
  ? JSON.parse(fs.readFileSync(DATA_FILE, "utf8"))
  : {};

function save() {
  fs.writeFileSync(DATA_FILE, JSON.stringify(data, null, 2));
}

const commands = [
  new SlashCommandBuilder()
    .setName("setchannel")
    .setDescription("Set the Twitch notification channel")
    .addChannelOption(option =>
      option
        .setName("channel")
        .setDescription("Notification channel")
        .setRequired(true)
    )
    .setDefaultMemberPermissions(PermissionFlagsBits.ManageGuild),

  new SlashCommandBuilder()
    .setName("linktwitch")
    .setDescription("Link your Twitch username")
    .addStringOption(option =>
      option
        .setName("username")
        .setDescription("Your Twitch username")
        .setRequired(true)
    ),

  new SlashCommandBuilder()
    .setName("unlinktwitch")
    .setDescription("Unlink your Twitch account"),

  new SlashCommandBuilder()
    .setName("status")
    .setDescription("Show Twitch notification setup"),

  new SlashCommandBuilder()
    .setName("promote")
    .setDescription("Promote your live Twitch stream"),
].map(command => command.toJSON());

let accessToken;
let tokenExpires = 0;

const liveStates = new Set();

async function getToken() {
  if (accessToken && Date.now() < tokenExpires) {
    return accessToken;
  }

  const url = new URL("https://id.twitch.tv/oauth2/token");

  url.search = new URLSearchParams({
    client_id: process.env.TWITCH_CLIENT_ID,
    client_secret: process.env.TWITCH_CLIENT_SECRET,
    grant_type: "client_credentials",
  });

  const response = await fetch(url, { method: "POST" });

  if (!response.ok) {
    throw new Error("Twitch authentication failed");
  }

  const result = await response.json();

  accessToken = result.access_token;
  tokenExpires = Date.now() + (result.expires_in - 60) * 1000;

  return accessToken;
}

async function twitchGet(endpoint) {
  const token = await getToken();

  const response = await fetch(
    `https://api.twitch.tv/helix/${endpoint}`,
    {
      headers: {
        "Client-ID": process.env.TWITCH_CLIENT_ID,
        Authorization: `Bearer ${token}`,
      },
    }
  );

  if (!response.ok) {
    throw new Error(`Twitch API error: ${response.status}`);
  }

  return response.json();
}

async function checkStreams() {
  for (const [guildId, server] of Object.entries(data)) {
    if (!server.channelId || !server.users) continue;

    const users = Object.entries(server.users);
    if (!users.length) continue;

    try {
      const query = users
        .map(([, user]) =>
          `user_login=${encodeURIComponent(user.login)}`
        )
        .join("&");

      const result = await twitchGet(`streams?${query}`);
      const currentlyLive = new Set();

      for (const stream of result.data) {
        const entry = users.find(([, user]) =>
          user.login.toLowerCase() ===
          stream.user_login.toLowerCase()
        );

        if (!entry) continue;

        const [discordId] = entry;
        const key = `${guildId}:${discordId}`;

        currentlyLive.add(key);

        if (!liveStates.has(key)) {
          const channel = await client.channels
            .fetch(server.channelId)
            .catch(() => null);

          if (channel && channel.isTextBased()) {
            const embed = new EmbedBuilder()
              .setColor(0x9146ff)
              .setTitle(`${stream.user_name} is live on Twitch!`)
              .setURL(`https://twitch.tv/${stream.user_login}`)
              .setDescription(stream.title || "Live now")
              .addFields({
                name: "Category",
                value: stream.game_name || "Unknown",
              });

            await channel.send({ embeds: [embed] });
          }
        }
      }

      for (const key of [...liveStates]) {
        if (
          key.startsWith(`${guildId}:`) &&
          !currentlyLive.has(key)
        ) {
          liveStates.delete(key);
        }
      }

      for (const key of currentlyLive) {
        liveStates.add(key);
      }
    } catch (error) {
      console.error("Stream check failed:", error.message);
    }
  }
}

client.once("ready", async () => {
  console.log(`Logged in as ${client.user.tag}`);

  const rest = new REST({ version: "10" })
    .setToken(process.env.DISCORD_TOKEN);

  await rest.put(
    Routes.applicationCommands(process.env.DISCORD_CLIENT_ID),
    { body: commands }
  );

  console.log("Slash commands registered.");

  setInterval(checkStreams, 60000);
  checkStreams();
});

client.on("interactionCreate", async interaction => {
  if (!interaction.isChatInputCommand()) return;

  const guildId = interaction.guildId;

  if (!guildId) {
    return interaction.reply({
      content: "Use this command inside a Discord server.",
      ephemeral: true,
    });
  }

  data[guildId] ??= { users: {} };

  const server = data[guildId];

  if (interaction.commandName === "setchannel") {
    server.channelId =
      interaction.options.getChannel("channel").id;

    save();

    return interaction.reply({
      content: "Twitch notification channel saved.",
      ephemeral: true,
    });
  }

  if (interaction.commandName === "linktwitch") {
    const login = interaction.options
      .getString("username")
      .trim()
      .toLowerCase();

    if (!/^[a-z0-9_]{1,25}$/.test(login)) {
      return interaction.reply({
        content: "Enter a valid Twitch username.",
        ephemeral: true,
      });
    }

    server.users[interaction.user.id] = { login };
    save();

    return interaction.reply({
      content: `Linked Twitch account: **${login}**`,
      ephemeral: true,
    });
  }

  if (interaction.commandName === "unlinktwitch") {
    delete server.users[interaction.user.id];
    save();

    return interaction.reply({
      content: "Your Twitch account was unlinked.",
      ephemeral: true,
    });
  }

  if (interaction.commandName === "status") {
    const count = Object.keys(server.users).length;

    return interaction.reply({
      content:
        `Notification channel: ${
          server.channelId ? `<#${server.channelId}>` : "Not set"
        }\nLinked Twitch accounts: ${count}`,
      ephemeral: true,
    });
  }

  if (interaction.commandName === "promote") {
    await interaction.deferReply({ ephemeral: true });

    const linkedUser = server.users[interaction.user.id];

    if (!linkedUser) {
      return interaction.editReply(
        "Link your Twitch account first using `/linktwitch`."
      );
    }

    if (!interaction.channel || !interaction.channel.isTextBased()) {
      return interaction.editReply(
        "I can't post in this channel."
      );
    }

    try {
      const result = await twitchGet(
        `streams?user_login=${encodeURIComponent(linkedUser.login)}`
      );

      const stream = result.data[0];

      if (!stream) {
        return interaction.editReply(
          "Your Twitch stream is currently offline."
        );
      }

      const embed = new EmbedBuilder()
        .setColor(0x9146ff)
        .setTitle(`${stream.user_name} is LIVE!`)
        .setURL(`https://twitch.tv/${stream.user_login}`)
        .setDescription(stream.title || "Come watch the stream!")
        .addFields(
          {
            name: "Category",
            value: stream.game_name || "Live",
            inline: true,
          },
          {
            name: "Viewers",
            value: String(stream.viewer_count),
            inline: true,
          }
        )
        .setFooter({ text: "Watch on Twitch" });

      await interaction.channel.send({
        content: `🔴 **${stream.user_name} is live!**`,
        embeds: [embed],
      });

      return interaction.editReply(
        "Your live stream promotion was posted!"
      );
    } catch (error) {
      console.error("Promotion error:", error.message);

      return interaction.editReply(
        "Couldn't check your Twitch stream. Try again later."
      );
    }
  }
});

client.login(process.env.DISCORD_TOKEN).catch(error => {
  console.error("Discord login failed:", error.message);
});
