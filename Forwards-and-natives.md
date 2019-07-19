## How to use plugin's forwards
```csharp
public void Activity_OnGetClientTime(int client, int recentTime, int totalTime)
{
	// called when Activity plugin gets player's time.
}
```

## How to use plugin's natives
```csharp
#include <activity>

int recent = Activity_GetClientRecentTime(client); // returns player's recent time (past 2 weeks).
int total = Activity_GetClientTotalTime(client); // returns player's total time.
```

Do not call these natives when the player connects - before Activity_OnGetClientTime function triggers: the recent time and the total time will be always 0. Use Activity_OnGetClientTime function to get the client's time on connect.