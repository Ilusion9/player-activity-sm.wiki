Forwards:
```csharp
public void Activity_OnGetClientTime(int client, int recentTime, int totalTime)
{
	// called when Activity plugin gets player's time.
}
```

Natives:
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