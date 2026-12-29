# Install in Claude Code

1. Run this in a terminal:

   ```bash
   mkdir -p ~/.claude/skills
   git clone https://github.com/petlabs-ai/motion.git ~/.claude/skills/pet-motion
   ```

   On Windows (PowerShell), replace `~/.claude/skills` with `$HOME\.claude\skills`.

2. Start Claude Code and type `/skills` (or ask "what skills do you have"). `motion-websites` should be listed.
3. Ask for a site: "Use motion-websites to build a landing page for my barbershop."

To use it in one project only, clone into `.claude/skills/pet-motion` inside that project instead.
To update: `cd ~/.claude/skills/pet-motion && git pull`.
