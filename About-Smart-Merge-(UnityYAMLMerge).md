## What UnityYAMLMerge Is
UnityYAMLMerge (also known as Smart Merge) is Unity’s built-in merge tool designed specifically for YAML-formatted assets — that is, the text-based .unity, .prefab, .mat, .anim, .asset, etc., files when Force Text serialization mode is enabled in Unity.

It attempts to automatically merge non-conflicting changes in these YAML files by understanding Unity’s internal structure rather than treating them as plain text.

Example:
If two developers modify different properties of a prefab, UnityYAMLMerge can merge those changes cleanly instead of creating a giant conflict block like a normal text merge would.

## ✅ Advantages:
1. Unity-aware merging: It understands Unity’s object references and serialized fields, so merges are smarter than with generic diff tools.
2. Reduced manual conflicts: Greatly decreases merge conflicts for .unity, .prefab, and .asset files in large teams.
3. Works with Git: Can be integrated with Git via .gitattributes as (merge=unityyamlmerge).
4. Cross-platform: Works on Windows, macOS, and Linux (included in Unity Editor installation).

## ⚠️ Limitations:
1. Not perfect: If both developers modify the same serialized field or property, you’ll still get a conflict — and sometimes Unity’s merge results need manual inspection.
2.  Text mode required: It only works if your Unity Editor uses Force Text serialization (Editor → Project Settings → Editor → Asset Serialization → Force Text).
3. Needs proper setup: You must configure your Git merge tool or .gitconfig to call UnityYAMLMerge. Otherwise, Git will just use a standard text merge.
4. No semantic understanding: It’s structure-aware, not meaning-aware. It won’t know if two visual changes conflict conceptually.

## ⚙️ Set up:
1. Add the .gitattributes to the repo
2. Open Unity → Edit → Project Settings → Editor: 
* Asset Serialization = Force Text
* Version Control = Visible Meta Files
3. Tell Git which files should use Smart Merge in .gitattributes:

   e.g. : `*.unity merge=unityyamlmerge eol=lf`

4. Register UnityYAMLMerge on each machine
    1) Repo-local config : 

       Run inside repo root (Affects only that repo):

       ```
       git config merge.tool unityyamlmerge
       git config mergetool.unityyamlmerge.trustExitCode false
       git config mergetool.unityyamlmerge.cmd '<path-to-unityyamlmerge> merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"'
       ```

        `<path-to-unityyamlmerge>` e.g. : C:\Program Files\Unity\Editor\\[VERSION]\Data\Tools\UnityYAMLMerge.exe

        `<path-to-unityyamlmerge>` e.g. : C:\Program Files (x86)\Unity\Editor\\[VERSION]\Data\Tools\UnityYAMLMerge.exe

        `<path-to-unityyamlmerge>` e.g. : /Applications/Unity/Hub/Editor/[VERSION]/Contents/Tools/UnityYAMLMerge

    2) Or use other option https://docs.unity3d.com/2022.3/Documentation/Manual/SmartMerge.html
       
