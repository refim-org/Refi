# Refi – the Refim method

The public method Refi works with: the loop it runs on, how to run a first
meeting, a check-in, a retro and a co-design, and how to keep the record.

The Refim app downloads the latest release and hands it to the user's AI CLI
(Claude Code first, Codex next). Method and app are updated independently.

```
AGENT.md              the loop, the sessions and how Refi keeps the record
skills/<session>/     one method per session: first-meeting, check-in, retro,
                      co-design
templates/            the shape of every record document
prompts/system.md     who Refi is and how it works - sent on every turn
                      ({method_dir} is filled in by the app)
prompts/check.md      checks each answer for unbacked product facts before it
                      reaches the person ($ARGUMENTS: the turn, as JSON)
conventions/chat.md   how conversations in the Refim app reach Refi
VERSION               version of this method release
```

Written in English on purpose; Refi speaks and writes the record in the user's
language. Origin: `refim-workspace/refim-agent` and `data/templates`, October 2026.
