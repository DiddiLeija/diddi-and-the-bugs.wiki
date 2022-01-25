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