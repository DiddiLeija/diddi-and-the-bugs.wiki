A bunch of frequently asked questions (with answers!).

## Tech specifications 

<details>
<summary><b>What platforms are currently supported?</b></summary>

Almost every platform has support, but it mostly depends on the distribution you pick on
[itch.io](https://diddileija.itch.io/diddi-and-the-bugs)... We have listed them below.

- Basically, the _Windows standalone_ (`windows.zip`) is available for modern versions of Windows.

- And both the _Pyxel executable_ (`pyxel_dist.zip`) and the _Python source_ (`source.zip`) can be used with
  [Pyxel](https://github.com/kitao/pyxel) in [all the platforms supported by this library](https://github.com/kitao/pyxel#specifications).

- We've stated that the _HTML version_ (`html_dist.zip`) is available for Linux, MacOS, Windows, and recently, Android. **Note:** For use
  in Android devices, by now, you must have a keyboard connected (since gameplay requires pressing keys).

</details>

---

<details>
<summary><b>What is the difference between the Windows-only distribution and the Pyxel executable?</b></summary>

The Windows executable (`windows.zip`) is built using [cx_Freeze](https://github.com/marcelotduarte/cx_Freeze), and does not
need Python or Pyxel installed. However, it is heavier than the other distributions, and may not work in old Windows versions.

And the Pyxel distribution (`pyxel_dist.zip`) is cross-platform, but requires Pyxel (either standalone or Python-packaged).

</details>

---

<details>
<summary><b>Should I have a certain Python version for running this game?</b></summary>

Yes. The current minimum requirement can be found [here](https://github.com/DiddiLeija/diddi-and-the-bugs#python-version).

This applies to the source code (`source.zip`) and the Pyxel executable (`pyxel_dist.zip`), although the latter could be used
without Python. On the Windows-only executable (`windows.zip`), maybe having an older Python installed could affect the rendering of the
program, so if you have Python installed, we don't recommend using the Windows-only distribution.

</details>

---

## Gameplay and hints

<details>
<summary><b>Where can I find hints or a guide to play?</b></summary>

Read https://github.com/DiddiLeija/diddi-and-the-bugs/blob/main/guide.md. It provides all what you need to get started.

</details>

---

<details>
<summary><b>Are there any "easter eggs"?</b></summary>

Sure! We hid some secret features. However, **you will have to find them by yourself!**

</details>

<!---
Developer note: Use this template for adding a details section:

<details>
<summary><b></b></summary>

</details>

--->