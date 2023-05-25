The Skelly webhooks currently provide real-time updates for Dota 2.

The API sends the most up-to-date information whenever something changes. Note that all fields are optional and might be empty at the beginning.

The following fields are provided:
* mmr (number): Player's current mmr
* confidence: Player's mmr confidence level
  gameMode?: string;
  lobbyType?: string;
  gameState?: string;
  players?: {
    steamId: string;
    accountId: string;
    name: string;
    hero: string; // npc short name
    team: number;
    role: number;
    team_slot: number;
    player_index: number;
  }[];
}
