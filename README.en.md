# tiktok-reel-reader

[Türkçe](README.md) | **English**

A skill made for all those "message me and comment to get the skill" videos on TikTok: copy the video link, give it to Claude with this skill and say "find this skill and install it".

Reads a TikTok link: caption, stats, music, comments, subtitles and a contact sheet of video frames. The Turkish skill is in `SKILL.md`, the English one in `SKILL.en.md`.

## Install

```powershell
git clone https://github.com/synex77/claude-skill-tiktok-reel-reader.git "$env:USERPROFILE\.claude\skills\tiktok-reel-reader"
```

To use the English version:

```powershell
Copy-Item "$env:USERPROFILE\.claude\skills\tiktok-reel-reader\SKILL.en.md" "$env:USERPROFILE\.claude\skills\tiktok-reel-reader\SKILL.md" -Force
```

Written for Windows 11. Folder paths and preferences in the files come from the original setup; adjust them for your computer. Models and programs are not included.
