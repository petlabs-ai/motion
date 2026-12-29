# Install in Codex

1. Put the skill where Codex reads skills (or inside the project):

   ```bash
   mkdir -p ~/.codex/skills
   git clone https://github.com/petlabs-ai/motion.git ~/.codex/skills/pet-motion
   ```

2. If your Codex setup reads `AGENTS.md` from the project, add this line to the project `AGENTS.md`:

   ```
   For any website, landing page, hero or redesign, read ~/.codex/skills/pet-motion/SKILL.md first, then pick a prompt from its PROMPTS.md.
   ```

3. Ask Codex: "Build a landing page for my tea shop using the Pet Motion skill."

To update: `cd ~/.codex/skills/pet-motion && git pull`.
