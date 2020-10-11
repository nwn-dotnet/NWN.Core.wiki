## Setup

1. Start with the latest clone of NWNX, NWN.Core and the nss2csharp fork:

https://nwnxee.github.io/unified/

https://github.com/nwn-dotnet/NWN.Core

https://github.com/nwn-dotnet/nss2csharp

2. Open the nss2csharp project in your favourite IDE.
3. Set a start configuration with the following arguments:

`"<NWNX_Repo_Path>/unified/Plugins/" "<NWN.Core_Repo_Path>/src/NWNX/Plugins"`

| Visual Studio       | Rider          |
| ------------- |:-------------:|
| <img src="https://i.imgur.com/w0ioZW8.png" width=600px />      | <img src="https://i.imgur.com/6MWDge5.png" width=900px /> |


## Updating to the latest NWNX release

Generation of plugin classes is automated using the nss2csharp tool, and will get you 99% of the way.

1. Pull the latest copy of NWNX and NWN.Core.
2. Open the NWN.Core project in your favourite IDE.
3. Empty the contents of the "<NWN.Core_Repo_Path>/src/NWNX/Plugins" folder.
4. Run the `nss2csharp` project as configured above.
5. Return to the NWN.Core project. You may see a few compile errors like these:
![](https://i.imgur.com/KTpZjvP.png)

These can usually be fixed by adding a `NwScript.` prefix to the faulting method call, or discarding the plugin class changes if they have not been modified in NWNX.

```diff
        public static void StartGuiTimingBar(uint player, float seconds, string script = "", int type = NWNX_PLAYER_TIMING_BAR_CUSTOM)
        {
            if (NWScript.GetLocalInt(player,  "NWNX_PLAYER_GUI_TIMING_ACTIVE") == NWScript.TRUE)
            return ;
            VM.NWNX.SetFunction(NWNX_Player, "StartGuiTimingBar");
            VM.NWNX.StackPush(type);
            VM.NWNX.StackPush(seconds);
            VM.NWNX.StackPush(player);
            VM.NWNX.Call();
-           int id = GetLocalInt( player, "NWNX_PLAYER_GUI_TIMING_ID") +1;
+           int id = NwScript.GetLocalInt( player, "NWNX_PLAYER_GUI_TIMING_ID") +1;
            NWScript.SetLocalInt(player,  "NWNX_PLAYER_GUI_TIMING_ACTIVE", id);
            NWScript.SetLocalInt(player,  "NWNX_PLAYER_GUI_TIMING_ID", id);
            NWScript.DelayCommand(seconds, () => INTERNAL_StopGuiTimingBar(player, script, id));
        }
```

```diff
        public static SkillFeat AddSkillFeatClass(SkillFeat skillFeat, int iClass)
        {
-           if (GetStringLength( skillFeat.sClasses) <255)
+           if (NwScript.GetStringLength( skillFeat.sClasses) <255)
            {
                int i;
                string sPad = "";
-               for (i=0; i<255-GetStringLength( skillFeat.sClasses); i++)
+               for (i=0; i<255-NwScript.GetStringLength( skillFeat.sClasses); i++)
                {
                    sPad = sPad+"0";
                }
                skillFeat.sClasses = sPad+skillFeat.sClasses;
            }
-           skillFeat.sClasses = GetStringLeft( skillFeat.sClasses, 254-iClass) +"1"+GetStringRight( skillFeat.sClasses, iClass);
+           skillFeat.sClasses = NwScript.GetStringLeft( skillFeat.sClasses, 254-iClass) +"1"+NwScript.GetStringRight( skillFeat.sClasses, iClass);
            return skillFeat;
        }

```

