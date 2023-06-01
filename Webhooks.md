# Description
The Skelly webhooks provide **real-time updates for Dota 2 and Valorant**.

The API sends the most up-to-date information using the POST method whenever something changes. Note that all fields are optional and may be empty at the beginning.

# Real-time data: Dota 2
The following fields are provided:
* **mmr** (number): Player's current mmr
* **confidence** (number): Player's mmr confidence level
* **gameMode** (string): The game mode played, e.g. "NONE", "GameMode_AllPick", or "GameMode_Turbo"
* **lobbyType** (string): The lobby type, e.g. "DOTA_lobby_type_name_custom_lobby"
* **gameState** (string): Either "playing", "idle" or "spectating"
* **players**: An array of player objects.

Player objects have the following fields:
* **steamId** (string): 64 bit steam id
* **accountId** (string): 32 bit account id, also known as friend id
* **name** (string): The player's name
* **hero** (string): The npc short name of the player, e.g. legion_commander
* **team** (number): The player's team, i.e. 2 for radiant and 3 for dire
* **role** (number): 0: no role defined; 1: Safelane, 2: Offlane, 4: Midlane, 8: Other, 16: Hard support, any other number no role defined
* **teamSlot** (number): A value between 0 and 4
* **playerIndex** (number): A value between 0-9 in standard games

# Message authentication

Skelly provides an message authentication, which allows you to get signed messages from Skelly. This feature is optional.

If you want messages to be signed, you can add a secret key to your webhook. The secret key should be between 10 and 50 characters long. Skelly then uses this secret to sign massages using HMAC-SHA256 (hash-based message authentication code). The signature is passed in the header "skelly-signature".

The webhook can contain a secret. The secret is an ASCII string containing HEX values. The string has a minimum of 20 and a maximum of 100 characters.

You should consider using a random byte generator meant for cryptography, e.g. crypto.randomBytes(16) to create 16 random bytes. The 16 random bytes could then be converted to a Base64 string.

# Sample server

This is a sample Node.js server listening to Skelly messages and verifying their authenticity.

```
const http = require("http");
const crypto = require("crypto");

const server = http.createServer(function (request, response) {
  if (request.method === "OPTIONS") {
    response.writeHead(200, {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "POST, GET, PUT, DELETE, OPTIONS",
      "Access-Control-Allow-Headers":
        "Access-Control-Allow-Headers, Origin,Accept, X-Requested-With,
         Content-Type, Access-Control-Request-Method,
         Access-Control-Request-Headers",
    });
    response.end();
  } else if (request.method === "POST") {
    var body = "";
    request.on("data", function (data) {
      body += data;
    });
    request.on("end", function () {
      console.log("Message: ", body);
 
      const signature = crypto.createHmac("sha256", "23EF34ES").update(body).digest("base64");
      const isSignatureValid = signature !== request.headers["skelly-signature"];
      console.log(`Signature is ${isSignatureValid ? "valid" : "invalid"}`);

      response.writeHead(200, { "Content-Type": "text/html", "Access-Control-Allow-Origin": "*" });
      response.end();
    });
  }
});

const port = 3510;
const host = "127.0.0.1";
server.listen(port, host);
```

# Adding webhooks
The user can either **manually add** a webhook (url and optional secret key) to his settings or your can forward him to a Skelly page to **automatically add** a webhook.

For automation forward the user to the following page: https://skelly.gg/webhook

And add the following query parameters to the link:
* **url** (mandatory): Your webhook url
* **source** (mandatory): Identify who you are (for the user to recognize you)
* **image** (optional): Image shown on the Skelly page (for the user to recognize you)
* **game** (mandatory): The game you want to get real-time data for. To get data for several games you can add this parameter multiple times. The supported games are 'dota2' and 'valorant'
* **secret** (optional): String of 10 to 50 characters

Here is a sample link for illustration purposes: https://skelly.gg/webhook?url=https://skelly.dotabod.com&source=dotabod&image=https://avatars.githubusercontent.com/u/117842146&game=dota2

Here a code example:

```
const baseUrl = "https://skelly.gg";
const queryParams: WebhookQueryParams = {
  url: "https://skelly.dotabod.com",
  source: "dotabod",
  image: "https://avatars.githubusercontent.com/u/117842146",
  game: "dota2",
};
 
const urlParams = new URLSearchParams(queryParams);
const url = baseUrl + "$" + urlParams.toString();
 
console.log(url);
```