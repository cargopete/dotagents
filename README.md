# cargopete/dotagents

A small public [kitbag](https://github.com/cargopete/kitbag) profile: a few MCP
servers (tokens only as `${ENV}` references — no secrets are stored here),
instructions, two rules, two commands and a skill.

Try it without writing anything to your machine:

```sh
kitbag diff github:cargopete/dotagents --to all
```

`kitbag inspect github:cargopete/dotagents --to all` shows what the profile
contains. Apply only if you want it on disk (`kitbag apply` asks first and
makes a backup).

This is a starter, not a personal setup. It follows the shape of
[kitbag's in-repo example profile](https://github.com/cargopete/kitbag/tree/main/examples/profile).
Copy or fork it, then put your own servers and rules in.
