## How to use plugin's forwards
```csharp
public void Activity_OnFetchClientTime(int client, int recentTime, int totalTime)
{
	// called when Activity plugin retrieves player's time - after player connects.
}
```

## How to use plugin's natives
```csharp
#include <activity>

int recent;
if (Activity_GetClientRecentTime(client, recent))
{
	// get client's recent time in seconds (past two weeks)
}

int total;
if (Activity_GetClientTotalTime(client, total))
{
	// get client's total time in seconds
}
```

Do not call these natives when the player connects - before Activity_OnFetchClientTime function triggers: the recent time and the total time will be always 0. Use Activity_OnFetchClientTime function to get the client's time on connect.