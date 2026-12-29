<a href="https://hexson.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hexson-dark.png">
    <img alt="Hexson" src="assets/hexson-light.png" width="300">
  </picture>
</a>

I make games. I build tools for game developers and AI agents.

Change a combat rule and the same fight can end differently. Where did the two runs first diverge? I built [doghouse](https://github.com/HeBtcd/doghouse) to replay the same inputs under different rules and find that exact step. When the difference is easier to see than to describe, [okdiff](https://github.com/HeBtcd/okdiff) traces motion across frames.

### Harness Engineering

When an agent changes a Unity editor tool, I want to see what happens when it actually clicks a button. [unity-editor-simulator](https://github.com/HeBtcd/unity-editor-simulator) drives a real editor window and checks which control received the click. With [stylus](https://github.com/HeBtcd/stylus), I can review the recording one click at a time.

Some decisions still need judgment. I keep my approach to design reviews and performance investigations in [skills](https://github.com/HeBtcd/skills). For rules I can check mechanically, like whether a function writes to shared state, I use [lambda-ray](https://github.com/HeBtcd/lambda-ray).

### Figma to Unity

A prefab keeps changing after the first import. Artists revise the design and programmers wire up scripts in Unity. I built [figma-unity-roundtrip](https://github.com/HeBtcd/figma-unity-roundtrip) so the next design update can land without undoing that work.

My Unity libraries live at [refactor-op](https://github.com/refactor-op). I write at [hexson.dev](https://hexson.dev/) and post on [X](https://x.com/hebtcd). You can also [email me](mailto:qwt7894561230@gmail.com).
