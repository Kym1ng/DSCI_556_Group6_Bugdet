# Social Budget App - Group #6

A social budgeting app that helps students plan, split, and manage shared expenses before spending, making group activities stress-free and financially fair.

## Features

### 1. Smart Shared Budget Planner
- AI-assisted budgeting tool that helps groups plan and split expenses before spending
- Users input their total budget and goals, and the system suggests fair allocations and spending categories
- Prevents overspending and confusion by setting expectations early
- Quick templates for common events (Trip, Party, Shared Living, Dining)
- Located at the start of event creation as the first step in the group setup flow

### 2. Intuitive Split Interface
- Clean, visual interface that lets users add expenses, assign people, and adjust contributions in real-time
- During and after events, users log purchases and instantly see how costs are divided
- Makes cost-splitting fast, transparent, and frustration-free, reducing group tension
- **Auto-detects recurring expenses** to save time
- Integrated within each event's main budgeting screen as the core interaction hub

### 3. Live Budget Dashboard
- Visual dashboard comparing planned vs. actual spending for each group
- Users can check progress, see who owes what, and monitor total group spending live
- Gives real-time clarity, preventing misunderstandings or unbalanced payments
- **Features:**
  - Spending insights and tips
  - Gentle alerts when close to budget limit
  - Customizable dashboard settings
  - Real-time budget tracking
- Accessible from the event overview, updating automatically as new expenses are added

### 4. Shared Expense Feed
- Dynamic feed showing all group transactions, receipts, and comments in chronological order
- Members can view expense updates, verify payments, and react with quick notes or emojis
- Keeps everyone informed without manual updates, improving communication and trust
- **Features:**
  - Emoji reactions (👍, ❤️, 😊, 🎉, 🔥, etc.)
  - Pinned posts for important notes like deadlines or payment reminders
  - Comments and social interactions
  - Receipt attachments
- Appears under each event's "Activity" tab as the shared financial timeline

## Project Structure

```
group_6/
├── index.html              # Entry point (redirects to login)
├── css/
│   └── theme.css          # Shared theme and styles
├── js/
│   └── navigation.js      # Navigation helper functions
├── pages/
│   ├── login.html         # Login page
│   ├── signup.html        # Sign up page
│   ├── dashboard.html     # Main dashboard (Live Budget Dashboard)
│   ├── budget-planner.html # Smart Shared Budget Planner
│   ├── split-interface.html # Intuitive Split Interface
│   ├── activity.html      # Shared Expense Feed
│   ├── receipt-detail.html # Receipt detail view
│   ├── visualization.html # Budget Analytics
│   └── profile.html       # User profile page
└── archive/               # Old prototype files
```

## Getting Started

1. Open `index.html` in a web browser (or navigate directly to `pages/login.html`)
2. Sign up for a new account or log in
3. Create a new budget plan using the Smart Budget Planner
4. Add expenses using the Split Interface
5. View activity feed and analytics

## Design Theme

The app uses a consistent design theme throughout:
- **Primary Color:** #007aff (iOS Blue)
- **Secondary Color:** #34c759 (Green)
- **Accent Color:** #00aaff (Light Blue)
- **Background:** #f0f2f5 (Light Gray)
- **Phone Container:** 375px × 812px (iPhone X size)

## Feedback Implementation

All feedback from the user research has been implemented:

✅ **Auto-detect recurring expenses** - Split interface detects and suggests similar past expenses  
✅ **Budget insights/tips** - Dashboard and analytics show spending insights  
✅ **Auto-suggest budget templates** - Budget planner includes quick templates  
✅ **Learn from past budgets** - AI suggestions based on past trips  
✅ **Gentle alerts** - Dashboard shows alerts when close to budget limit  
✅ **Customizable dashboard** - Settings button for dashboard customization  
✅ **Pinned posts** - Activity feed supports pinned important messages  
✅ **Emojis/reactions** - Activity feed includes emoji reactions and comments  

## Navigation

The app includes a bottom navigation bar with 5 main sections:
- 🏠 Home (Dashboard)
- 📋 Activity (Expense Feed)
- ➕ New (Budget Planner)
- 📊 Analytics (Visualization)
- 👤 Profile

## Browser Support

Works best in modern browsers (Chrome, Firefox, Safari, Edge) with CSS Grid and Flexbox support.

