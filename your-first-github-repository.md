# Your First GitHub Repository (I Just Did This Yesterday)

**TL;DR**: I published my first public GitHub repo this week. Took 15 minutes. Here's exactly how I did it, including the parts where GitHub yelled at me.

---

## Why I'm Writing This

Yesterday I stared at an empty GitHub repository creation page for longer than I want to admit.

I had code. I had a README. I had Git installed. I just... hadn't done this before.

**Captain Awkward says**: It's okay to not know things. Everyone starts somewhere.

So here's the guide I wish I had. Step-by-step. No assumptions. The mistakes included.

---

## What You Need Before Starting

- ✅ GitHub account (free at github.com)
- ✅ Git installed (`git --version` in terminal)
- ✅ Code in a folder somewhere
- ✅ A README.md file (explains what your code does)

That's it. You don't need to be an expert. I wasn't.

---

## Step 1: Get Your Code Ready

**If you already have a Git repo**, skip to Step 2.

**If you're starting fresh** (like I was):

```powershell
# Go to your project folder
cd C:\Users\YourName\Source\your-project

# Initialize Git
git init

# Stage everything
git add .

# Make your first commit
git commit -m "Initial commit: Brief description of what this is"
```

**My example:**
```powershell
cd C:\Users\dsdul\Source\vscode-aspnet-core-settings
git init
git add .
git commit -m "Initial commit: VS Code settings for ASP.NET Core"
```

**What just happened:** You created a local Git repository. Your code has a history now. One commit. That's all you need.

---

## Step 2: Go to Your GitHub Repositories

**URL**: https://github.com/[YourUsername]?tab=repositories

Replace `[YourUsername]` with your actual GitHub username.

**Why start here?**
- Confirms you're logged in
- Shows what repos you already have
- Easy to find the "New" button

**Bob Ross says**: No pressure, friend. We're just exploring. Everything's easy when you know where the buttons are.

---

## Step 3: Click "New"

**Location**: Green button, top-right corner, next to the search bar.

**What happens**: Takes you to https://github.com/new

This is the repository creation form. Deep breath. It's simpler than it looks.

---

## Step 4: Fill in the Form

### Repository Name
Type your project name. Rules:
- Lowercase preferred
- Hyphens instead of spaces
- No special characters

**My example**: `vscode-aspnet-core-settings`

**Good names:**
- `my-first-api`
- `budget-tracker`
- `learning-python`

**Bad names:**
- `MyProject` (uppercase)
- `my project` (space)
- `project!!!` (special chars)

---

### Description (Optional but Do It Anyway)

One sentence. What does this do?

**My example**: 
```
Stop VS Code from breaking your Razor files. Battle-tested settings for ASP.NET Core development.
```

**Why add this?**
- Shows up in search results
- Tells people what this is at a glance
- Makes your profile look professional

**Seth Godin says**: Clarity beats cleverness. Just tell people what it does.

---

### Public or Private?

Pick **Public** if you want people to see it.

This was my first public repo. Nerve-wracking? A little. Worth it? Absolutely.

---

### Initialize This Repository With...

**CRITICAL**: If you already have code locally (you do), **UNCHECK EVERYTHING**.

- ❌ Add a README file
- ❌ Add .gitignore
- ❌ Choose a license

**Why?** You already have these files. If GitHub creates them too, you'll get conflicts when you try to push.

**Spock says**: Logical approach - maintain single source of truth. Your local files are canonical.

---

## Step 5: Create Repository

Click the green "Create repository" button.

**What happens:** GitHub creates an empty repo and shows you setup instructions.

You'll see a URL like:
```
https://github.com/YourUsername/your-repo-name.git
```

**That's your repository URL.** You'll need it in 30 seconds.

---

## Step 6: Connect Your Code to GitHub

GitHub shows you commands. Run these in your terminal:

### Command 1: Add the Remote
```powershell
git remote add origin https://github.com/YourUsername/your-repo-name.git
```

**What it does:** Links your local Git repo to the GitHub repo.

**Expected output:** None. Silence means success.

---

### Command 2: Rename Your Branch
```powershell
git branch -M main
```

**What it does:** Renames your branch from `master` to `main` (GitHub's standard).

**Expected output:** None.

---

### Command 3: Push Your Code
```powershell
git push -u origin main
```

**What it does:** Uploads your code to GitHub.

**Expected output:**
```
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Writing objects: 100% (7/7), 8.05 KiB | 8.05 MiB/s, done.
To https://github.com/YourUsername/your-repo-name.git
 * [new branch]      main -> main
```

**Success signs:**
- ✅ "Writing objects: 100%"
- ✅ "[new branch] main -> main"

**If it fails**, see "Common Problems" below.

---

## Step 7: Check Your Work

Go to: https://github.com/YourUsername/your-repo-name

**What you should see:**
- ✅ Your README displays
- ✅ Your files are there
- ✅ Your description shows under the repo name
- ✅ Green "Code" button is clickable

**Refresh if needed** - sometimes takes a few seconds.

---

## Step 8: Add Topics (The Part That Confused Me)

**Location:** Click the ⚙️ gear icon next to "About" (top-right area).

**What pops up:** A form with "Topics" field.

**How to add topics:**
1. Type a topic
2. Press **Enter** (turns into a blue tag)
3. Type next topic
4. Press **Enter** again
5. Repeat
6. Click "Save changes"

**My topics:**
```
vscode
aspnetcore
razor-pages
csharp
dotnet
developer-tools
```

**Topic rules** (GitHub is STRICT):
- ✅ Lowercase only
- ✅ Hyphens allowed
- ❌ No spaces
- ❌ No uppercase

**Where I screwed up:**
- Tried `ASP.NET` → Error. Used `aspnetcore` instead.
- Tried `Razor Pages` → Error. Used `razor-pages` instead.
- Tried pasting all topics at once → Didn't work. Had to add one-by-one.

**Captain Hopper says**: Follow the protocol exactly. GitHub's parser is unforgiving.

**Why topics matter:**
- Makes your repo searchable
- Shows up in topic pages (github.com/topics/vscode)
- Helps people find your work

---

## Common Problems I Hit

### "Remote origin already exists"

**Fix:**
```powershell
git remote remove origin
git remote add origin https://github.com/YourUsername/your-repo.git
```

---

### "Updates were rejected"

**Cause:** You initialized the GitHub repo with files (README, license).

**Fix:**
```powershell
git pull origin main --allow-unrelated-histories
# Resolve any conflicts
git push -u origin main
```

**Better:** Don't initialize with files if you have local code.

---

### Topic won't save

**Error:** "Repository topics must start with a lowercase letter..."

**Fix:** Use only lowercase letters, numbers, and hyphens. No spaces. No special characters.

**Examples:**
- ❌ `VS Code` → ✅ `vscode`
- ❌ `C#` → ✅ `csharp`
- ❌ `ASP.NET Core` → ✅ `aspnetcore`

---

## What Happens After You Publish

### Your repo is now:
- ✅ Publicly visible
- ✅ Searchable on GitHub
- ✅ Cloneable by anyone
- ✅ Part of your developer portfolio

### Making changes later:
```powershell
# Edit your files
git add .
git commit -m "Describe what you changed"
git push
```

That's it. No more `-u origin main` needed - tracking is set up.

---

## How Long This Takes

**My first time:**
- 2 min: Fill out form
- 3 min: Push code
- 5 min: Fight with topics (learning curve)
- 5 min: Verify everything works

**Total:** ~15 minutes

**Second time:** 5 minutes.

**You learn fast.**

---

## What I Learned

**1. Topics are pickier than I expected**
GitHub enforces strict lowercase rules. Just go with it.

**2. Don't initialize repo if you have local files**
Saves you conflict headaches.

**3. The description matters**
First thing people see. Make it clear.

**4. It's less scary than it seems**
I overthought this. It's just: create repo, push code, add topics. Done.

**Brené Brown says**: Showing up is brave. Publishing that first repo? That's you showing up.

---

## The Actual Repository

Want to see the repo I created? 

👉 https://github.com/DDulac/vscode-aspnet-core-settings

It's a VS Code settings fix for ASP.NET Core developers. Solves a formatter issue that ate 85 minutes of my life.

If you're building .NET apps in VS Code, grab it.

---

## What's Next

I'm building DeadWax - an ASP.NET Core supply chain system - and documenting the journey.

This was my first public repo. Won't be my last.

**Next up:**
- Share this on LinkedIn (#BuildingInPublic)
- Write about the blog automation workflow I'm using
- Keep shipping code and sharing what I learn

---

## Resources

**Helpful links:**
- GitHub Docs: https://docs.github.com/en/repositories
- Markdown Guide: https://guides.github.com/features/mastering-markdown/
- GitHub Topics: https://github.com/topics

**My stuff:**
- This repo: https://github.com/DDulac/vscode-aspnet-core-settings
- DeadWax: https://github.com/DDulac/DeadWax
- More coming soon

---

## Final Thoughts

If you're reading this and you haven't published your first repo yet: **do it today**.

It took me 15 minutes. It'll take you less because you have this guide.

**Steve Krug says**: Don't make people think. Here's the checklist:
1. Get code in a folder
2. `git init`, `git add .`, `git commit`
3. Create repo on GitHub
4. Push code
5. Add topics
6. Done

You just became someone who ships code publicly. That's worth celebrating.

**Mr. Rogers says**: I'm proud of you. I hope you know that, I am.

Now go publish something. 🚀

---

**About**

I'm Dave. I build things and document what I learn.

**Find me:**
- GitHub: [@DDulac](https://github.com/DDulac)
- Building: [DeadWax](https://github.com/DDulac/DeadWax)
- First blog post: [Stop VS Code from Breaking Your Razor Files](https://github.com/DDulac/vscode-aspnet-core-settings/blob/main/BLOG_POST.md)

**Did this help?** Star the repo or share it with someone publishing their first project.

---

*November 15, 2025*  
*#BuildingInPublic #GitHub #FirstRepo #LearnInPublic*
