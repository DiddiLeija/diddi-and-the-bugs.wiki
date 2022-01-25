A bunch of frequently asked questions (with answers!).

## Tech specifications 

<details>
<summary>What platforms are currently supported?</summary>

Basically, the Windows standalone (`windows.zip`) is available for modern versions of Windows.

And both the Pyxel executable (`pyxel-dist.zip`) and the Python source (`source.zip`) can be used with
[Pyxel](https://github.com/kitao/pyxel) in [all the platforms supported by this library](https://github.com/kitao/pyxel#specifications).

</details>

<details>
<summary>What is the difference between the Windows-only distribution and the Pyxel executable?</summary>

The Windows executable (`windows.zip`) is built using [cx_Freeze](https://github.com/marcelotduarte/cx_Freeze), and does not
need Python or Pyxel installed. However, it is heavier than the other distributions, and may not work in old Windows versions.

And the Pyxel distribution (`pyxel-dist.zip`) is cross-platform, but needs Pyxel (standalone or packaged).

</details>

<details>
<summary>Should I have a certain Python version for running this game?</summary>

Yes. The current requirement can be found [here](https://github.com/DiddiLeija/diddi-and-the-bugs#python-version).

This applies for the source code (`source.zip`) and the Pyxel executable (`pyxel-dist.zip`, although this can be used
without Python). On the Windows-only executable (`windows.zip`), maybe using an older Python could affect the rendering of the
program, so if you have Python, we don't recommend using the Windows-only distribution.

</details>

## Gameplay and hints

<details>
<summary>Where can I find hints or a guide to play?</summary>

Read https://github.com/DiddiLeija/diddi-and-the-bugs/blob/main/guide.md. It provides all what you need to start.

</details>

<details>
<summary>Are there any "easter eggs"?</summary>

Sure! We hid some secret features. However, you will have to find them by yourself!

</details>

<!---
Developer note: Use this template for adding a details section:

<details>
<summary></summary>

</details>

--->