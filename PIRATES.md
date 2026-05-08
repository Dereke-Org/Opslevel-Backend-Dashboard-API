# 🏴‍☠️ The Pirate's Code of Conduct 🏴‍☠️

## Ahoy, Brave Sailor!

Welcome aboard the Opslevel Backend Dashboard API vessel! This here be the Pirate's Code - a set of guidelines fer all crew members who wish to contribute to this fine project. As the ancient pirates knew, even in the wild seas, a code of conduct keeps the ship sailin' smooth and the crew workin' in harmony.

*"The code is more what ye'd call 'guidelines' than actual rules... but we take 'em seriously!"* - Captain Barbossa (probably)

## 📜 Table of Contents

- [The Captain's Welcome](#-the-captains-welcome)
- [Core Principles](#-core-principles-the-pirates-way)
- [Code of Conduct](#-code-of-conduct-how-we-treat-our-crew)
- [Contribution Guidelines](#-contribution-guidelines-joinin-the-crew)
- [Commit Message Conventions](#-commit-message-conventions-logbook-entries)
- [Pull Request Etiquette](#-pull-request-etiquette-reportin-to-the-quartermaster)
- [Code Review Guidelines](#-code-review-guidelines-inspectin-the-rigging)
- [Pirate Glossary](#-pirate-glossary-speakin-the-language)
- [Reporting Issues](#-reporting-issues-soundin-the-alarm)
- [Enforcement](#-enforcement-walkin-the-plank)

## 🎩 The Captain's Welcome

Every sailor on this ship, whether ye be a grizzled sea dog or a fresh-faced cabin boy, deserves respect and fair treatment. We be buildin' software together, and that means workin' as a crew. This code ensures every member of our motley crew can contribute their best work in a safe and welcomin' environment.

## ⚓ Core Principles (The Pirate's Way)

### 1. **Respect for All Hands on Deck**
Every crew member, regardless of their experience level, background, or position, deserves respect and dignity. We all started as landlubbers once!

### 2. **Collaborative Spirit**
Pirates may be known fer pillagin', but in our ship, we share knowledge freely and help each other navigate troubled waters.

### 3. **Quality Above All**
Like a ship must be seaworthy, our code must be reliable, tested, and well-crafted. No scuttlin' the ship with shoddy work!

### 4. **Open Communication**
Speak yer mind freely but kindly. If ye spot troubled waters ahead, sound the alarm clearly and respectfully.

### 5. **Continuous Learnin'**
The seas of technology be ever-changin'. We embrace new knowledge and share our discoveries with the crew.

## 🤝 Code of Conduct (How We Treat Our Crew)

### Expected Behavior (Sailin' Right)

All crew members be expected to:

- **Use welcomin' and inclusive language** - We be pirates, but friendly ones!
- **Respect different viewpoints and experiences** - Every sailor's got their own tale
- **Accept constructive criticism gracefully** - Even the best navigator needs course correction sometimes
- **Focus on what be best fer the crew** - The ship comes before personal glory
- **Show empathy toward fellow crew members** - We all face squalls from time to time
- **Give credit where credit be due** - Honor those who help ye find treasure
- **Keep discussions professional and on-topic** - Save the sea shanties fer the tavern!

### Unacceptable Behavior (Mutinous Actions)

The followin' behaviors will not be tolerated aboard this vessel:

- **Harassment or discrimination** - Based on race, gender, orientation, disability, age, religion, or any other characteristic
- **Trolling or insulting comments** - Keep yer cutlass sheathed in discussions
- **Personal or political attacks** - We're here to code, not to brawl
- **Public or private harassment** - No marooning of crew members!
- **Publishing others' private information** - Without explicit permission (no doxxing, ye scallywag!)
- **Unwelcome sexual attention or advances** - Keep it professional, sailor!
- **Other conduct which could be considered inappropriate** - Use yer common sense!

### Inclusive Language

While we embrace pirate speak fer fun, remember:
- Avoid gendered language when not necessary ("folks" instead of "guys")
- Use people-first language ("person with disability" not "disabled person")
- Be mindful that not everyone speaks English as a first language
- When in doubt, be clear over clever

## 🗺️ Contribution Guidelines (Joinin' the Crew)

### Before Ye Start

1. **Read the README.md** - Know yer ship before sailin'
2. **Check existing issues** - Someone might already be charterin' that course
3. **Discuss major changes** - Open an issue first fer big expeditions
4. **Follow the code style** - When in Rome... or on a pirate ship!

### The Contribution Process

#### 1. **Claim Yer Task**
- Comment on an issue ye wish to tackle
- Wait fer a maintainer to assign it to ye
- If no issue exists, create one first!

#### 2. **Prepare Yer Vessel**
```bash
# Fork and clone the repository
git clone https://github.com/your-username/Opslevel-Backend-Dashboard-API.git
cd Opslevel-Backend-Dashboard-API

# Add upstream remote
git remote add upstream https://github.com/original-org/Opslevel-Backend-Dashboard-API.git

# Create a new branch
git checkout -b feature/yer-amazing-feature
```

#### 3. **Do Yer Work**
- Write clean, documented code
- Follow existing patterns and conventions
- Add tests fer new functionality
- Update documentation as needed

#### 4. **Test Yer Changes**
```bash
# Run all tests
go test ./...

# Run linter
golangci-lint run

# Test locally
go run ./cmd/api
```

#### 5. **Commit Yer Changes**
See [Commit Message Conventions](#-commit-message-conventions-logbook-entries) below

#### 6. **Push and Create Pull Request**
```bash
git push origin feature/yer-amazing-feature
```

## 📝 Commit Message Conventions (Logbook Entries)

Every good ship needs a proper logbook! Our commit messages follow the **Pirate Commit Convention**:

### Format

```
Arr! <type>: <subject>

<optional body>

<optional footer>
```

### Types (What Kind of Voyage)

- **Arr! feat:** - New feature (a new treasure discovered!)
- **Arr! fix:** - Bug fix (patchin' holes in the hull)
- **Arr! docs:** - Documentation changes (updatin' the ship's logs)
- **Arr! style:** - Code style changes (swabbin' the deck)
- **Arr! refactor:** - Code refactoring (reorganizin' the cargo hold)
- **Arr! test:** - Adding or updating tests (provin' seaworthiness)
- **Arr! chore:** - Maintenance tasks (general ship upkeep)
- **Arr! perf:** - Performance improvements (catchin' more wind in the sails)

### Examples

```bash
# Good commit messages
git commit -m "Arr! feat: Add service health monitoring endpoint"
git commit -m "Arr! fix: Resolve database connection leak in metrics handler"
git commit -m "Arr! docs: Update API endpoint documentation fer teams"
git commit -m "Arr! test: Add integration tests fer dashboard summary"

# Commit with body
git commit -m "Arr! refactor: Reorganize repository layer structure

Moved database operations to separate packages fer better
maintainability. Each entity now has its own repository.

Closes #123"
```

### Rules fer Good Logbook Entries

1. **Start with "Arr!"** - Because we're pirates!
2. **Use the imperative mood** - "Add feature" not "Added feature"
3. **Keep the subject line under 72 characters** - Be concise, matey!
4. **Capitalize the subject line** - Proper ship logs are proper
5. **No period at the end of subject** - Save ink!
6. **Separate subject from body** - With a blank line
7. **Explain the what and why** - Not the how (that's what the code shows)
8. **Reference issues** - Use "Closes #123" or "Relates to #456"

## 🔍 Pull Request Etiquette (Reportin' to the Quartermaster)

### Creating a Pull Request

When ye open a PR, make sure ye include:

#### 1. **Clear Title**
```
Arr! feat: Add team management API endpoints
```

#### 2. **Description Template**
```markdown
## What This PR Does (The Treasure)
Brief description of what ye've accomplished

## Why These Changes (The Reason)
Explain why these changes be needed

## How to Test (Prove It Works)
1. Step-by-step instructions
2. Expected behavior
3. Test credentials if needed

## Screenshots (If Applicable)
Show yer work!

## Checklist (Did Ye Remember?)
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Code follows style guidelines
- [ ] All tests pass
- [ ] No new warnings
- [ ] Reviewed own code first

## Related Issues
Closes #123
Relates to #456
```

#### 3. **Keep PRs Focused**
- One feature per PR
- Small, reviewable changes
- If it's too big, split it into multiple PRs

#### 4. **Link Issues**
- Reference related issues
- Use "Closes #123" to auto-close issues

### Responding to Review Feedback

- **Be gracious** - Reviewers be helpin' ye!
- **Ask questions** - If feedback unclear, ask fer clarification
- **Make changes promptly** - Don't leave the crew waitin'
- **Mark conversations resolved** - After addressin' them
- **Thank reviewers** - A little gratitude goes a long way

### Don't:
- Get defensive about criticism
- Ignore feedback
- Force-push without warning
- Merge your own PRs (unless ye be a maintainer)

## 👀 Code Review Guidelines (Inspectin' the Rigging)

### For Reviewers

#### Review with Respect
- **Be kind and constructive** - We're helpin', not attackin'
- **Explain why** - Don't just say "change this"
- **Suggest solutions** - Offer alternatives
- **Appreciate good work** - Leave positive comments too!
- **Ask questions** - "Could we..." instead of "You should..."

#### Review Template
```markdown
## Overall Assessment
Brief summary of the changes and yer thoughts

## Strengths (What Be Good)
- Specific positive aspects
- Good patterns used

## Suggestions (What Could Be Better)
- Constructive feedback
- Alternative approaches

## Questions (What Be Unclear)
- Things needin' clarification

## Verdict
- ✅ Approve
- 💬 Comment (non-blocking feedback)
- 🔄 Request Changes (blocking issues)
```

#### What to Look For
- **Correctness** - Does the code work?
- **Tests** - Is it properly tested?
- **Documentation** - Is it explained?
- **Style** - Does it match our conventions?
- **Performance** - Any obvious issues?
- **Security** - Any vulnerabilities?
- **Maintainability** - Can others understand it?

### For Authors (Receiving Review)

- **Don't take it personally** - It's about the code, not ye
- **Respond to all comments** - Even if just "Done" or "Fixed"
- **Ask fer clarification** - If ye don't understand
- **Update the PR** - Address feedback promptly
- **Thank reviewers** - They be takin' time to help!

## 🗣️ Pirate Glossary (Speakin' the Language)

To keep our communication consistent and fun, here be common development terms in pirate speak:

### Project Terms
- **Repository** → Treasure Chest / Ship
- **Code** → Treasure / Cargo
- **Branch** → Course / Route
- **Commit** → Logbook Entry
- **Pull Request** → Request to Come Aboard / Reportin' to Quartermaster
- **Merge** → Joinin' the Fleet / Combinir' Forces
- **Bug** → Barnacle / Leak / Scurvy
- **Feature** → Treasure / New Provision
- **Deployment** → Settin' Sail / Launchin'
- **Production** → The High Seas
- **Development** → Safe Harbor / Port
- **Testing** → Provin' Seaworthiness

### Team Terms
- **Contributor** → Crew Member / Sailor
- **Maintainer** → Captain / Quartermaster
- **Reviewer** → First Mate / Inspector
- **User** → Fellow Sailor / Trader
- **Developer** → Shipwright / Navigator

### Technical Terms
- **API** → Trading Post / Port of Call
- **Database** → Treasure Vault / Hold
- **Server** → Ship / Vessel
- **Client** → Tradeship / Friendly Vessel
- **Endpoint** → Port / Harbor
- **Documentation** → Ship's Logs / Charts
- **Configuration** → Ship's Orders / Course Settings
- **Error** → Storm / Troubled Waters
- **Success** → Fair Winds / Smooth Sailin'

### Action Terms
- **Build** → Construct / Forge
- **Deploy** → Set Sail / Launch
- **Debug** → Hunt the Barnacles / Patch Holes
- **Refactor** → Reorganize the Hold
- **Optimize** → Catch More Wind / Lighten the Load
- **Document** → Chart / Record in Logs

## 🚨 Reporting Issues (Soundin' the Alarm)

### If Ye Find a Bug

1. **Search existing issues** - Someone might've spotted it already
2. **Create a new issue** using this template:

```markdown
## The Problem (What Be Wrong)
Clear description of the issue

## Steps to Reproduce (How to Encounter the Beast)
1. First step
2. Second step
3. See error

## Expected Behavior (What Should Happen)
What ye expected to see

## Actual Behavior (What Actually Happened)
What ye actually saw

## Environment (Yer Ship's Details)
- OS: [e.g., Ubuntu 20.04]
- Go Version: [e.g., 1.19]
- API Version: [e.g., v1.2.3]

## Additional Context (Extra Details)
Any other information
```

### If Ye Want a Feature

1. **Search existing feature requests**
2. **Create a new issue** with the "enhancement" label:

```markdown
## Feature Request (New Treasure to Seek)
Clear description of the feature

## Use Case (Why We Need It)
Explain the problem this solves

## Proposed Solution (How It Could Work)
Yer ideas fer implementation

## Alternatives Considered (Other Routes)
Other approaches ye thought about
```

### Reporting Code of Conduct Violations

If ye witness or experience behavior that violates this code:

1. **Document the incident** - Date, time, what happened
2. **Contact the maintainers** - Via email (conduct@opslevel.example.com)
3. **Be specific** - Include links, screenshots if appropriate
4. **Maintain confidentiality** - Don't discuss publicly

All reports will be:
- Reviewed promptly
- Kept confidential
- Investigated thoroughly
- Handled fairly

## ⚖️ Enforcement (Walkin' the Plank)

### Our Responsibilities

Project maintainers (the ship's officers) be responsible fer:
- Clarifying standards of acceptable behavior
- Taking appropriate and fair corrective action
- Removing, editing, or rejecting contributions that violate the code
- Banning temporarily or permanently any contributor fer behaviors deemed inappropriate, threatening, offensive, or harmful

### Enforcement Actions

Depending on the severity and frequency of violations:

1. **Warning** - A private, written warnin'
2. **Temporary Ban** - Temporary block from interactin' with the project
3. **Permanent Ban** - Permanent exile from the project

### Appeal Process

If ye believe an enforcement action was in error:
1. Contact the project leadership
2. Provide yer perspective
3. Leadership will review and respond

## 🌊 Final Words

Remember, mateys: we're all in the same boat! This code exists to ensure our ship runs smooth and everyone aboard feels welcome and valued. 

- **Be kind** to yer fellow sailors
- **Write quality code** that'll withstand storms
- **Communicate clearly** so all can understand
- **Help others** as ye were helped
- **Have fun** - we're pirates, after all!

The best crew is one where every sailor can contribute their best work. Let's build somethin' amazing together!

**Fair winds and followin' seas to all who sail with us!** ⛵

---

*This Pirate's Code be adapted from the [Contributor Covenant](https://www.contributor-covenant.org/) version 2.1, with a hearty dose of pirate spirit. Some rules be based on common open-source practices, all translated fer yer piratin' pleasure!*

**Questions about the code?** Open an issue or contact the maintainers. We're here to help ye navigate these waters!

🏴‍☠️ **"Not all treasure is silver and gold, mate."** - Captain Jack Sparrow 🏴‍☠️
