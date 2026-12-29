# Install in any other agent

Any agent that can read files can use Pet Motion.

1. Clone or download the repo and keep the folder together:

   ```bash
   git clone https://github.com/petlabs-ai/motion.git pet-motion
   ```

2. Tell the agent where it is, in its system prompt, rules file or the first message:

   ```
   You have a skill in ./pet-motion. Read ./pet-motion/SKILL.md before any website job.
   Pick one prompt from ./pet-motion/PROMPTS.md, read it in full, then build.
   ```

3. For an agent with no file access at all, paste `SKILL.md` and one prompt file into the chat.

## MCP or tool agents

If your agent only takes a single instruction, give it this one:

```
Read https://raw.githubusercontent.com/petlabs-ai/motion/main/SKILL.md and follow it.
The prompt index is https://raw.githubusercontent.com/petlabs-ai/motion/main/PROMPTS.md.
```
