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

int recent;
if (Activity_GetClientRecentTime(client, recent))
{
	// returns player's recent time (past 2 weeks).
}

int total;
if (Activity_GetClientTotalTime(client, total))
{
	// returns player's total time.
}
```

Do not call these natives in OnClientConnect, OnClientConnected, OnClientAuthorized, OnClientPutInServer, OnClientPreAdminCheck or OnClientPostAdminCheck. You have Activity_OnGetClientTime function to get the client's time on connect.