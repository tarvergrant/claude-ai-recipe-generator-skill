# 🛒 Shopping List App + Recipe Generator

A two-part project: a Claude AI skill that generates weekly meal plans with a structured ingredient JSON output, and a standalone HTML shopping list app that consumes that JSON and turns it into a printable, interactive checklist.

---

## 📁 Repository Structure

```
/
├── shopping-list.html           # The shopping list web app
├── recipe-generator.skill       # The Claude recipe-generator skill (contains SKILL.md)
└── README.md                    # This file
```

---

## Part 1 — Installing the Claude Skill

The `SKILL.md` file teaches Claude how to generate a weekly meal plan and output a machine-readable ingredient JSON. Here's how to add it to your Claude environment.

### Step 1 — Open Claude.ai Settings

1. Go to [claude.ai](https://claude.ai) and log in
2. Click your profile icon in the bottom-left corner
3. Select **Settings**

### Step 2 — Create a Project

Skills work best inside a **Claude Project**, which gives Claude persistent context across conversations.

1. From the sidebar, click **Projects** → **New Project**
2. Give it a name, e.g. `Meal Planner`
3. Click into the project

### Step 3 — Add the Skill as Project Instructions

1. Inside your project, click **Edit project instructions** (or **Set project knowledge**)
2. Extract `recipe-generator.skill` and open the `SKILL.md` inside, then **copy the entire contents**
3. Paste it into the project instructions field
4. Save

> 💡 **What this does:** Claude will now read the skill instructions at the start of every conversation inside this project, so it knows exactly how to generate recipes and format the JSON output.

---

## Part 2 — Generating a Meal Plan

Once the skill is installed, start a new conversation inside your project and prompt Claude:

### Example Prompts

**Basic:**
```
Generate a shopping list and recipes for a full week of meals.
```

**With preferences:**
```
Generate a weekly meal plan. I want vegetarian, gluten-free, and dairy-free meals.
You can assume I have pantry staples like oil, salt, and spices.
```

**From an existing ingredient list:**
```
Here are the ingredients I already have:
- chicken breast, 1.5 lbs
- broccoli, 2 cups
- rice, 2 cups

Generate recipes and a consolidated shopping list from these.
```

### What Claude Will Output

Claude will:
1. Ask a few quick clarifying questions (scope, dietary restrictions, pantry flexibility)
2. Show a meal plan outline for your approval
3. Generate a downloadable **`.docx`** file with all recipes
4. Post the **ingredient summary JSON** directly in the chat, like this:

```json
{
  "ingredient_summary": [
    { "name": "chicken breast", "quantity": "1.5 lbs" },
    { "name": "broccoli", "quantity": "2 cups" },
    { "name": "jasmine rice", "quantity": "2 cups dry" }
  ]
}
```

**Copy this JSON** — you'll paste it into the shopping list app in the next step.

---

## Part 3 — Using the Shopping List App

### Running the App

The shopping list is a single self-contained HTML file — no installation or internet connection required (after first load).

Open `shopping-list.html` in any modern browser (Chrome, Firefox, Safari, Edge).

---

### Using the App

#### Step 1 — Paste the JSON

In the **JSON editor panel** at the top of the app, replace the sample content with the ingredient summary JSON that Claude generated:

```json
{
  "ingredient_summary": [
    { "name": "chicken breast", "quantity": "1.5 lbs" },
    { "name": "broccoli", "quantity": "2 cups" }
  ]
}
```

#### Step 2 — Render the List

Click **↻ Render List**. The shopping list card will appear below, formatted as a lined notepad with all your ingredients.

#### Step 3 — Use It While Shopping

- **Tap any item** to check it off (it'll be crossed out and dimmed)
- Items can be unchecked by tapping again

#### Step 4 — Export

| Button | Output |
|---|---|
| **⬇ Save as Image** | High-resolution `.png` of the list card |
| **⬇ Save as PDF** | Print-ready `.pdf` with interactive checkboxes — click to check off items in any PDF reader (Adobe Acrobat, Preview, Chrome, etc.) |

---

## End-to-End Workflow Summary

```
Claude (with SKILL.md)
        │
        │  generates
        ▼
  recipes.docx  +  ingredient JSON (in chat)
                          │
                          │  paste into
                          ▼
                 shopping-list.html
                          │
                          │  tap to check off  /  export
                          ▼
               PNG image  or  PDF printout
```

---

## JSON Format Reference

The app expects this exact structure. Names and quantities can be anything — just keep the `ingredient_summary` key and the `name` / `quantity` fields per item.

```json
{
  "ingredient_summary": [
    { "name": "ingredient name", "quantity": "amount + unit" }
  ]
}
```

**Valid examples:**
```json
{ "name": "olive oil",     "quantity": "3 tbsp" }
{ "name": "garlic",        "quantity": "1 head" }
{ "name": "coconut milk",  "quantity": "2 cans (14 oz each)" }
```

---

## Requirements

| Component | Requirement |
|---|---|
| Shopping list app | Any modern browser — no install needed |
| Claude skill | Claude.ai account (any plan) |
| Recipe `.docx` export | Opened in Microsoft Word, Google Docs, or LibreOffice |

---

## Tips

- **Regenerating the list?** Just paste new JSON and click Render — the app updates instantly
- **Adding items manually?** Edit the JSON directly in the text area before rendering
