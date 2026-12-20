# QuickSearch
QuickSearch is a search plugin for [KeePass 2](http://www.KeePass.info), designed to provide instant search results. It serves as replacement to the built-in QuickFind toolbar control, offering an enhanced user experience.

## Table of Contents
- [Usage](#usage)
- [Installation and Uninstallation](#installation-and-uninstallation)
- [Development](#development)
- [Changelog](#changelog)
- [Credits](#credits)
- [License](#license)
- [Contact](#contact)

## Usage
QuickSearch provides instant results as you type. A password entry is a match if all words separated by whitespace occur within one or multiple fields, regardless of their position in the field.

 If you need to make a more complex search, you can still use `CTRL+F` to open the search from KeePass.

**Warning:** If you search in fields that have in-memory protection, they will be decrypted and remain unencrypted in memory for a while.

<img src="https://github.com/user-attachments/assets/04a44465-8d92-4a78-ba3b-5f0d6fdf890c" height="440" alt="QuickSearch plugin filtering entries" />

### Shortcuts
- **Activate Search Box**: `CTRL+E`
- **Focus Password List from Search Box**: `ENTER`
- **Clear Search Box**: `ESCAPE` (if the search box is empty, the `ESCAPE` action configured in KeePass is executed)

### Additional Features
- **Dynamic Search Box Color**: Changes based on search results and focus (adjust in `Tools` > `Options…` > `Quick Search`).
- **Quick Settings Panel**: Customize search settings easily by clicking the magnifying glass icon next to the search box.
- **Integrates seamlessly with KeePass**: Respects following KeePass settings
  - Search for passwords in quick searches
  - Exclude expired entries in quick searches
  - Unhide empty data
  - Focus quick search box when restoring from taskbar
  - Focus quick search box when restoring from tray
  - Alternating item background color
  - Grouping in Entry List
  - Group search options

<img src="https://github.com/user-attachments/assets/e2cd2c2c-bf5a-4ae7-bc94-afee530f05e4" height="300" width="379" align="left" alt="Settings for QuickSearch in KeePass" />
<img src="https://github.com/user-attachments/assets/e1ecf93a-da98-4c3b-8924-9c32c425ff19" height="300" width="406" alt="KeePass with opened Quick Settings Panel" />

## Installation and Uninstallation
### Installation
1. Download `QuickSearch.plgx` from the [latest Release](https://github.com/CennoxX/KeePass-QuickSearch/releases/latest).
2. Move `QuickSearch.plgx` into your KeePass Plugins folder (`Tools` > `Plugins…` > `Open Folder`).
3. Provide administrator permission to copy to the folder.
4. Restart KeePass to complete the installation.

### Uninstallation
1. Remove `QuickSearch.plgx` from your KeePass Plugins folder.
2. Provide administrator permission to remove the file.
3. Remove all `Item`s in `%AppData%\KeePass\KeePass.config.xml` under `/Configuration/Custom` with `Key`s beginning with `QuickSearch`
4. Restart KeePass to complete the uninstallation.

## Development
1. **Clone the repository**
2. **Install dependencies**:
   - Install **Microsoft .NET Framework 4.6.2 Developer Pack** from the official Microsoft website:  
     https://dotnet.microsoft.com/download/dotnet-framework
   - Alternatively, install it via winget:
     ```powershell
     winget install Microsoft.DotNet.Framework.DeveloperPack.4.6
     ```
3. **Build the project**:
   - Every time after making changes, build the QuickSearch project in the solution
4. **Ensure KeePass is not running**:
   - Before starting the debug process, make sure there are no running instances of KeePass.
5. **Start debugging**:
   - Start the debug process to test your changes.
6. **Ignore assertion errors**:
   - Ignore potential KeePass assertion errors that may occur, for example when using custom DPI scaling settings.

You can skip step 3 by adding the following to the Build Events of the KeePass project. Pre-build event:
```bat
if "$(BuildingInsideVisualStudio)" == "true" "$(MSBuildBinPath)\msbuild.exe" "$(SolutionDir)QuickSearch.csproj" /p:Configuration=$(Configuration)
```
Post-build event:
```bat
del /s /q "$(ProjectDir)obj\*.*"
```

You can skip step 6 by adding the following at the start of Main() of KeePass:
```c#
#if DEBUG
  Debug.Listeners.Clear();
#endif
```

## Changelog
### [v2.45](../../releases/tag/2.45)
- **Added**: Regex search support
- **Added**: Support for group path option
- **Added**: Support for match diacritics option
- **Changed**: Improve focus and selection handling
- **Changed**: Update KeePass submodule
- **Changed**: Change to forked KeePass submodule
- **Fixed**: Update KeePass translations and texts
- **Fixed**: Make search box padding DPI-independent

<details>
<summary>Full Changelog</summary>

### [v2.44](../../releases/tag/2.44)
- **Added**: Respect unhide empty data option
- **Added**: Default colors for dark theme with KeeTheme
- **Added**: Icon for QuickSearch tab in KeePass options
- **Changed**: Improved focus and selection behavior
- **Changed**: Save options directly when closing the options
- **Changed**: Update KeePass submodule
- **Fixed**: Color settings not being saved correctly
- **Fixed**: Search button placement inside the search box for dark mode
- **Fixed**: Designer serialization errors

### [v2.43](../../releases/tag/2.43)
- **Added**: Search in group path option
- **Added**: Ignore search settings of groups option
- **Changed**: Search word parts in all fields at the same time
- **Changed**: Use KeePass resources directly
- **Changed**: Update KeePass submodule
- **Fixed**: Fix display of line breaks in comments
- **Fixed**: Update deprecated GitHub actions

### [v2.42](../../releases/tag/2.42)
- **Added**: Respect group search options (right click on group > Edit Group... > Properties > Searching entries in this group: ...)
- **Fixed**: Don't reset password list from searched tag etc. initially, when no search was done

### [v2.41](../../releases/tag/2.41)
- **Fixed**: `CTRL+E` was captured globally

### [v2.40](../../releases/tag/2.40)
- **Fixed**: Show previously partially cut off text in options.

### [v2.39](../../releases/tag/2.39)
- **Fixed**: Crash on missing KeeTheme.

### [v2.38](../../releases/tag/2.38)
- **Added**: Alternating item backgrounds in search.
- **Added**: Add placeholder text to search box.

### [v2.37](../../releases/tag/2.37)
- **Added**: Localize the quick settings panel using KeePass localization.
- **Added**: Use search combobox items like KeePass search.
- **Added**: Search in tags.
- **Added**: Add tooltip to search box.
- **Fixed**: Group search and exclude expired entries in some cases.
- **Fixed**: Groupbox color with the dark theme from the KeeTheme plugin.

### [v2.36](../../releases/tag/2.36)
- **Changed**: Shortcut to activate search box now `CTRL+E`.
- **Changed**: Use modern default colors.
- **Changed**: Updated icons to avoid copyright issues.
- **Changed**: Align settings with KeePass aesthetics.
- **Fixed**: Color selection with the dark theme from the KeeTheme plugin.

### [v2.35](../../releases/tag/2.35)
- **Added**: Show passwords in groups.
- **Added**: Search in group names.

### [v2.34](../../releases/tag/2.34)
- **Added**: Sync KeePass search settings.
- **Added**: Consistent use of KeePass settings for focus.
- **Added**: Reset search on empty search box.
- **Added**: Always hide KeePass QuickFind.
- **Changed**: Revised PlgX creation.
- **Fixed**: Option exclude expired entries.
- **Fixed**: Display of entries on reset.
- **Fixed**: Text formatting of expired entries.

### [v2.33](../../releases/tag/2.33)
- **Added**: Respect KeePass settings when focusing the search box on restoring from tray or minimized.
- **Added**: KeePass2.x as a submodule.

### [v2.32](../../releases/tag/2.32)
- **Fixed**: Shortcut to activate search box, now `CTRL+SHIFT+X`.
- **Added**: Focus password list from search box on `ENTER`.
- **Added**: Clear search box on `ESCAPE`, use the `ESCAPE` action configured in KeePass if the search box is empty.
- **Added**: Focus search box on restoring from tray or minimized state.
- **Added**: Strike out expired entries.

### [v2.31](../../releases/tag/2.31)
- **Fixed**: Search functionality issue after sync.
- **Added**: `CTRL+Backspace` deletes the last word.

### v2.30
- **Changed**: Updated build configuration.

### v2.29
- **Fixed**: Compatibility issues.

### v2.28
- **Fixed**: Automatic check for updates.

### v2.27
- **Added**: Automatic check for updates.

### v2.26
- **Added**: `CTRL+SHIFT+F` shortcut for activating search textbox.

### v2.17
- **Fixed**: Support KeePass 2.17.

### v2.13 b0.0.0.2
- **Fixed**:  QuickSearch.config will now be saved in the application directory if `PreferUserConfiguration==false`.
- **Added**: Custom mouse cursor for `ColorSelectButton`.

### v0.3
- **Changed**: Configuration system updated; settings now stored in the KeePass config file instead of `QuickSearch.config`.
- **Changed**: Redistributable format updated to `.plgx` from `.dll`.
- **Fixed**: Support KeePass 2.28 and likely earlier versions (untested).

</details>

## Credits
Original version by [Gordon Venem](https://profon.wordpress.com/quicksearch/)<br />
With contributions by [Dominik Reichl](https://sourceforge.net/u/dreichl/profile/), [Alex Vallat](https://sourceforge.net/u/alexvallat/profile/) and [Laurens von Assel](https://github.com/biolauri)<br />
Current development by [CennoxX](https://github.com/CennoxX/)<br />
Icons by David Vignoni, licensed under [LGPL 2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html)

## License
QuickSearch contains code under different terms. See [LICENSE](LICENSE) for details.

- **Original code** by Gordon Venem: The original author never released QuickSearch under a license, so no license is granted for these parts. He agreed to its further development under the condition that the source code of changed versions is published:
  - On 2014-11-25, in the [KeePass discussion forum on SourceForge](https://sourceforge.net/p/keepass/discussion/329221/thread/d8e1696d/#8156), he asked that the source code be provided whenever changes to his software are released.
  - On 2015-12-16, when asked about moving the plugin to GitHub and continuing its development ([comment](https://profon.wordpress.com/quicksearch/#comment-842)), he raised no objection and only recommended replacing the icons ([reply](https://profon.wordpress.com/quicksearch/#comment-844)). The icons have since been replaced.
- **Contributions by other authors** remain under the copyright of their respective authors.
- **Modifications by CennoxX** are licensed under the [GNU General Public License v2.0 or later](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) (`GPL-2.0-or-later`), the same license as KeePass.

Contributions are accepted under `GPL-2.0-or-later`.

## Contact
For questions, issues, or discussions, visit the [GitHub Issues page](https://github.com/CennoxX/keepass-quicksearch/issues) or check out the [GitHub Discussions page](https://github.com/CennoxX/keepass-quicksearch/discussions).
