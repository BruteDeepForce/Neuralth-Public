<div align="center">

<img src="assets/header.svg" width="100%" alt="Neuralth — your notes, as a living brain">

<br>

<img src="https://img.shields.io/github/v/release/BruteDeepForce/neuralth-releases?style=for-the-badge&label=release&color=4cc38a&labelColor=0d1117" alt="Latest release">
<img src="https://img.shields.io/badge/macOS-Apple_silicon-4cc38a?style=for-the-badge&logo=apple&logoColor=4cc38a&labelColor=0d1117" alt="macOS, Apple silicon">
<img src="https://img.shields.io/badge/notes-plain_Markdown-4cc38a?style=for-the-badge&logo=markdown&logoColor=4cc38a&labelColor=0d1117" alt="Plain Markdown">
<img src="https://img.shields.io/badge/sync-your_own_GitHub-4cc38a?style=for-the-badge&logo=git&logoColor=4cc38a&labelColor=0d1117" alt="Sync with your own GitHub">

<br><br>

### Your notes, as a living brain.

Neuralth is a Markdown notebook that maps every note onto a 3D brain.<br>
Your files stay on your disk, links become neurons, and your own GitHub repo keeps every version.

<br>

<a href="https://github.com/BruteDeepForce/neuralth-releases/releases/latest/download/Neuralth-mac-arm64.dmg">
  <img src="https://img.shields.io/badge/%E2%86%93_Download_for_macOS-4cc38a?style=for-the-badge&logo=apple&logoColor=0d1117&labelColor=4cc38a" height="46" alt="Download for macOS">
</a>

<sub>Apple silicon · .dmg &nbsp;·&nbsp; Windows and Linux coming soon</sub>

<br><br>

<img src="assets/brain.jpg" width="100%" alt="Neuralth Brain view: notes shown as neurons on a 3D brain">

</div>

<br>

## `> whoami`

```console
$ neuralth --about

  ◉  plain markdown      every note is a .md file in a folder you choose
  ◉  [[links]]           connect ideas, see backlinks, renames update every link
  ◉  brain view          a procedurally generated 3D brain, one neuron per note
  ◉  graph view          the whole vault as a 2D network, coloured by folder
  ◉  github sync         fetch · pull · commit · push to a private repo you own
  ◉  keyboard first      ⌘K open · ⌘N new · ⌘\ sidebar · ⌘G brain

  no account. no server. works offline.
```

## `> ls ./views`

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/view.jpg" alt="View mode: a rendered Markdown note">
      <p align="center"><b>View</b><br><sub>Notes render as you read them. Click any paragraph to edit it in place.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/graph.jpg" alt="Graph mode: notes as connected nodes">
      <p align="center"><b>Graph</b><br><sub>See how your ideas link together. Find the hubs, spot the orphans.</sub></p>
    </td>
  </tr>
</table>

## `> git status`

<table>
  <tr>
    <td width="46%" valign="top">
      <img src="assets/source-control.jpg" alt="Source Control panel with changed and incoming notes">
    </td>
    <td valign="top">

Connect your own **private** GitHub repository once. The Source Control panel shows exactly what changed:

```diff
  CHANGES
! Black holes.md         M
! 2026-12-02.md          M
+ Wormholes.md           U

  FROM GITHUB
+ Dark matter.md         A
! Reading list.md        M
```

| | |
|---|---|
| ⟳ **Fetch** | check GitHub for new changes |
| ↓ **Pull** | bring them into your vault |
| ✓ **Commit** | save a version with a message |
| ↑ **Push** | send it to your repository |

</td>
  </tr>
</table>

## `> install`

1. Download **[Neuralth-mac-arm64.dmg](https://github.com/BruteDeepForce/neuralth-releases/releases/latest/download/Neuralth-mac-arm64.dmg)**
2. Open it and drag **Neuralth** into **Applications**
3. Launch it and choose the folder where your notes live

<details>
<summary><b>macOS says it can't verify the developer?</b></summary>

<br>

Neuralth is not notarized by Apple yet, so macOS blocks the first launch. To open it once:

1. Try to open Neuralth, then close the warning.
2. Go to **System Settings → Privacy & Security**.
3. Scroll down and click **Open Anyway** next to Neuralth.

Or from the Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Neuralth.app
```

After that it opens normally.

</details>

## `> report --bug`

Found something broken or have an idea? [Open an issue](https://github.com/BruteDeepForce/neuralth-releases/issues).

<br>

<div align="center">

<img src="assets/icon.png" width="72" alt="Neuralth logo">

<sub>© 2026 Neuralth. All rights reserved.<br>
This repository hosts release builds only. The source code is private.</sub>

</div>
