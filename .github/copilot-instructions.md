# GitHub Copilot Instructions for Show Mod Updates

## Mod Overview and Purpose

Show Mod Updates is a mod for RimWorld that adds information about which mods have been updated since the last time you saved your game. It checks for updates both for active mods and for RimWorld itself.

## Key Features and Systems

- **Update Check**: On startup, the mod checks for updates to the active mods and RimWorld based on the most recent save. If you load an older save, it rescans based on that save.
- **Mod List**: Displays a list of updated mods with links to Steam, changelog, or other defined links. Discord links are also shown if available.
- **Mod Location**: Indicates if the mod is in the local mod folder or the Steam folder.
- **All Installed Mods Check**: Allows checking all installed mods instead of just enabled mods.
- **Online Mod Info**: Fetches mod info from Steam.
- **Sort by Update Date**: Sorts the mod list by update date.
- **Game Log Backup**: Logs a list of changed mods in the game log in case of a crash before you can show the window.

## Coding Patterns and Conventions

- **C# Files**: The mod consists of 8 C# files, with each file containing a single class. The classes are named according to their functionality, such as `Dialog_ModUpdates`, `OptionListingUtility_DrawOptionListing`, etc.
- **XML Files**: The mod uses 1 XML file for its definitions, located in the `Defs` folder. The file is named `UpdateInfo.xml` and contains a single `TabulaRasa.UpdateDef` definition.
- **Harmony Patches**: The mod uses Harmony patches to modify the behavior of certain RimWorld methods. The patches are located in the `HarmonyPatches` folder and are named according to the method they patch.
- **ModWithUpdateInfo Class**: This class is used to store information about each mod, such as its name, version, and links. It has a `PopulateLinks` method that populates these links based on the mod's description.

## XML Integration

The mod uses a single XML file for its definitions, located in the `Defs` folder. The file is named `UpdateInfo.xml` and contains a single `TabulaRasa.UpdateDef` definition. This definition is used to store information about the mod, such as its name, version, and links.

## Harmony Patching

The mod uses Harmony patches to modify the behavior of certain RimWorld methods. The patches are located in the `HarmonyPatches` folder and are named according to the method they patch. The following are the Harmony patches used in the mod:

- `OptionListingUtility_DrawOptionListing`: Patches the `DrawOptionListing` method to add a new option for checking all installed mods.
- `SavedGameLoaderNow_LoadGameFromSaveFileNow`: Patches the `LoadGameFromSaveFileNow` method to check for updates when loading a game.
- `Widgets_ButtonText`: Patches the `ButtonText` method to add a new button for showing the mod list.

## Suggestions for Copilot

- **C# Snippets**: Add snippets for the following common tasks:

    - Creating a new dialog class
    - Creating a new Harmony patch
    - Adding a new mod link

- **XML Snippets**: Add snippets for the following common tasks:

    - Creating a new `TabulaRasa.UpdateDef` definition
    - Adding a new mod link to a definition

- **Code Formatting**: Add a code formatter that follows the conventions used in the mod, such as naming classes and methods according to their functionality and using PascalCase for class names and camelCase for method names.

- **Documentation**: Add documentation for the following common tasks:

    - Creating a new dialog class
    - Creating a new Harmony patch
    - Adding a new mod link

- **Testing**: Add a testing framework that allows testing the mod's functionality, such as checking for updates when loading a game or showing the mod list.

By following these instructions, you can create a high-quality and effective GitHub Copilot experience for the Show Mod Updates mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

