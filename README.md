# sh1zya Toy Factory

An Advent of 0G agent on 0GM-2.0 that remembers a Christmas wish and learns one new trick per door.

## What it remembers

The Christmas wish from Door I, quoted back with its date on Door IV and again on Door VII: a year full of good luck, fun adventures, and pleasant surprises, with hopes to travel to snowy places, build something people genuinely enjoy, and start every morning with good coffee and zero alarms.

## The seven doors

- Door I The Mailroom: the wish letter names the agent sh1zya.
- Door II The Toy Factory: a chat app with /gadget, /wish, /jingle, and /library commands invents TinselTwister, the automatic present wrapper that goes Sproing-a-loop and matches ribbon color to wrapping paper.
- Door III The Library: the chat log plus The sh1zya Toy Factory Library, a 1,150 entry fictional manual, saved into account memory with a 111,839 token memory write.
- Door IV The Whispering Gallery: fresh-session recall quotes the wish verbatim with the date 24 Dec 2026.
- Door V The Workbench: 0gm-memory saves Hermes Agent workbench sessions and recalls the 25 Dec database decision, append-only JSONL plus in-model memory.
- Door VI The Reindeer Stables: three tools, add_to_gift_list, fetch_gadget_blueprint, and set_sleigh_reminder, called by the agent from what it remembers.
- Door VII The Sleigh Launch: shipped public, wish asked one more time, Memory Card shared.

## How it runs

Calls go to https://router-api.0g.ai/v1/chat/completions with model 0gm-2.0 and header X-0G-Source-Id: advent-of-0g. The API key comes from the same pc.0g.ai account that claimed the calendar and is never committed.

## Next

Keep using the agent through January so the memory stays warm, then grow the toy factory: more gadgets, a bigger library, and tools that fetch real things.
