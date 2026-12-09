# Installation and publishing guide

## ChatGPT: native Skills (if enabled)

Download the standalone skill ZIP. In ChatGPT, open the Skills management interface (availability and labels depend on plan/workspace), choose upload/import, select the ZIP and complete the review or scan. Enable the skill if required. Test with “Use Happyfying Creative Intelligence to generate 10 distinct creative concepts for [brief].” If the Skills option is absent, use Projects below. Official guide: https://help.openai.com/en/articles/20001066-skills-in-chatgpt

## ChatGPT: Projects (works as a manual skill equivalent)

1. Unzip the standalone skill archive.
2. Create a project called Happyfying Creative Intelligence in the sidebar.
3. Upload all eight Markdown files from the skill folder and its references directory. If the project has fewer available file slots, combine the references into one Markdown document or upload only the relevant ones.
4. Open project instructions; paste the body of SKILL.md (everything after the second YAML delimiter). Add: “Use the uploaded reference files by filename; the references/ prefix is not a required path in this project.”
5. Start a chat within the project and use a sample prompt. Keep sensitive client material in separate private projects; do not publish it with this repository.

Official documentation: https://help.openai.com/en/articles/10169521-projects-in-chatgpt

## ChatGPT: custom GPT alternative

If your account can create GPTs, open https://chatgpt.com/gpts/editor. Name it Happyfying Creative Intelligence. Paste the SKILL.md body into Instructions, upload the seven reference files under Knowledge, and configure available capabilities as needed. Add the filename-resolution sentence from the Projects instructions. Test in Preview. Save privately first; choose link sharing or public listing only if desired and permitted. The GitHub repository and a shared GPT are separate distribution methods. https://help.openai.com/en/articles/8554397-creating-a-gpt

## Claude

In a Claude account with custom Skills enabled, open the Skills section (often under Customize or Settings), choose upload/create from file, and upload the standalone ZIP. Enable it and test using the sample prompts. For Claude Code, copy the extracted skill folder into `.claude/skills/` in your project, or `~/.claude/skills/` for personal use. For Codex and other Agent Skills hosts, use their current supported skill directory or import UI; do not assume one installation path works everywhere. See https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview and https://agentskills.io/specification.

## Publish publicly on GitHub (browser method)

1. Sign into GitHub and open https://github.com/new.
2. Choose your account or organization and repository name `happyfying-creative-intelligence`. Suggested description: Open AI creative strategy skill: 150 frameworks, 200 hooks, ad scripts and testing playbooks.
3. Choose **Public**. Initialize with a README if required for browser uploading; the supplied README and LICENSE should replace any generated versions. Do not choose a second conflicting license.
4. Extract the GitHub repository ZIP on your computer. Open its outer `happyfying-creative-intelligence` folder. Use Add file > Upload files in the new repository. Drag the contents of that outer folder (README.md, GUIDE.md, examples.md, LICENSE, and the inner skill folder) into the upload area. Preserve the inner folder and references paths. If the browser flattens folders, use the terminal method below instead.
5. Commit with message `Initial release v1.0.0`. Verify the README renders and the inner folder contains SKILL.md and seven references.
6. Optional: on Releases, select Draft a new release, create tag `v1.0.0`, title `Happyfying Creative Intelligence v1.0.0`, attach the standalone skill ZIP, and publish. This makes installation easy for others.
7. Share the actual public repository URL: `https://github.com/YOUR-USERNAME/happyfying-creative-intelligence` (replace placeholder with your username). Add topics such as `agent-skills`, `advertising`, `creative-strategy`, `performance-marketing`, `chatgpt`, `claude`.

Official GitHub guide: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository and https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository

## Terminal alternative (Mac or Linux)

Create an empty public repository without initializing files. Extract the repository ZIP, open Terminal and run from its outer directory (replace path and username):

```bash
cd ~/Downloads/happyfying-creative-intelligence
git init -b main
git add .
git commit -m "Initial release v1.0.0"
git remote add origin https://github.com/YOUR-USERNAME/happyfying-creative-intelligence.git
git push -u origin main
```

Authenticate with GitHub's supported method if prompted. Do not paste credentials into the skill or repository. If Git requests identity, configure your preferred name and GitHub noreply email before committing. Verify the public repository in a signed-out browser.

## Everyday workflow

Use the modes IDEATE, HOOKS, STATIC, VIDEO, ITERATE, TEST and AUDIT. Supply product/URL, audience, offer, objective, language, brand constraints, format and any approved proof. Request outputs by count. For best iteration, share actual performance metrics privately with context and ask for testable hypotheses. See examples.md.

## Public release checklist

Review the proposed MIT license and copyright attribution before publishing. Check every file for secrets or private information. Run examples in your host and inspect that concepts differ, unsupported claims are flagged, and outputs honor brand constraints. Record host/version and feedback. The initial package is structurally validated, not certified by any AI platform.
