# A second game: Drive Away

Flag Runner was written for this package. To check that the package also fits a game that was not, it was added to a local build of [Drive Away](https://starfungames.com/en/games/drive-away), a released Unity game by the same author (Google Play and web). This is a local test: the build on the stores does not contain Flagsmith.

![Drive Away before and after the season_force flag changes from 0 to 2: the same run, green on the left and snowy on the right](media/drive-away.png)

## What was done

Drive Away already had its own remote values, called traits: numbers with defaults in code that a hosted JSON file could override. The URL for that file was never set, so nothing was ever served. Flagsmith now fills that gap:

1. The package was added to `Packages/manifest.json`.
2. One new script (below, 56 lines) turns Flagsmith flags into the game's traits document. Adding Flagsmith changed no existing game file.
3. A flag named `season_force` was created on the self-hosted server with the Agent Skill's script. It maps to the game's `season.force` trait: 0 follows the calendar, 2 forces the Christmas season.

The web build took about three minutes and succeeded on the first try (Unity 6000.6.0f1, IL2CPP, WebGL). In the browser the game asked the server for its flags every 2 seconds, as Flag Runner does.

## What happened

With a scripted player steering, `season_force` was changed from 0 to 2 about five seconds into a run. Two seconds later the ground was white and the trees had snow on them. The run was not restarted. The take is in the demo video.

When the flag was already 2 at load, the game opened in the Christmas season from the title screen, with its sleds, presents and decorated trees along the road.

## Limits

- The build in the video also carries two small fixes to the game's roadside props (a fence model and where smashable rows sit). They were found while recording and have nothing to do with Flagsmith.
- One flag was exercised. The bridge passes every flag that matches a known trait, including the `difficulty.*` values, but those were not tested.
- A change made while the title screen is showing does not repaint the ground until a run starts. That is how the game redraws its palette, not a package limit.
- The test ran against the local self-hosted server with a 2-second refresh. A released build would point at a real server and use the 60-second default.

## The bridge script

```csharp
using System.Collections.Generic;
using System.Globalization;
using System.Text;
using Flagsmith;
using UnityEngine;

namespace StarfunGames.DriveAway
{
    /// <summary>
    /// Feeds Drive Away's remote traits (DriveAwayTraits) from Flagsmith. A flag named season_force is the trait
    /// season.force: underscores stand for the dots, because Flagsmith feature names cannot contain dots. Only enabled
    /// flags with a numeric value that match a known trait are passed on, and the game's own validation and clamps
    /// still apply. Demo wiring: it points at a local self-hosted server and refreshes every 2 s.
    /// </summary>
    public static class DriveAwayFlagsmith
    {
        [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
        private static void Start()
        {
            var file = Resources.Load<TextAsset>("flagsmith");
            if (file == null) return;
            var conn = JsonUtility.FromJson<Conn>(file.text);
            var go = new GameObject("Flagsmith");
            Object.DontDestroyOnLoad(go);
            var flagsmith = go.AddComponent<FlagsmithBehaviour>();
            flagsmith.FlagsChanged += Apply;
            flagsmith.Init(new FlagsmithOptions { EnvironmentKey = conn.environment_key, ApiUrl = conn.api_url }, refresh: 2f);
        }

        private static void Apply(Flags flags)
        {
            var known = new HashSet<string>(DriveAwayTraits.Keys);
            foreach (var key in DriveAwayDifficulty.Limits.Keys) known.Add(key);
            var json = new StringBuilder("{\"traits\":[");
            var any = false;
            foreach (var flag in flags.All)
            {
                var key = flag.Name.Replace('_', '.');
                if (!flag.Enabled || !known.Contains(key)) continue;
                if (!float.TryParse(flag.Value, NumberStyles.Float, CultureInfo.InvariantCulture, out var value)) continue;
                json.Append(any ? "," : "").Append("{\"key\":\"").Append(key).Append("\",\"value\":")
                    .Append(value.ToString(CultureInfo.InvariantCulture)).Append('}');
                any = true;
            }

            json.Append("]}");
            if (!DriveAwayTraits.ApplyDocument(json.ToString())) return;
            var game = Object.FindAnyObjectByType<DriveAwayGame>();
            // The game rechecks its season on the title screen; this makes a flag change show at once.
            if (game != null) game.SendMessage("RecheckSeason", SendMessageOptions.DontRequireReceiver);
        }

        [System.Serializable]
        private class Conn { public string api_url; public string environment_key; }
    }
}
```
