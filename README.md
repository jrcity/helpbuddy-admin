# HelpBuddy Admin Dashboard

Operations and analytics dashboard for managing the **HelpBuddy** services marketplace — built with **Next.js (App Router)**, **TypeScript**, **Appwrite**, **Redux Toolkit**, **TanStack Table**, and **Recharts**.

---

## Key Capabilities

- **Executive Analytics:** `StatsDashboard`, `RevenueChart`, `BookingDurationChart`, `CustomerRetentionChart`, `Barchart`, `PieChart`
- **Marketplace Management:** `ServicesTable`, `CategoryTable`, `EditCategoryForm`, `TopServiceTable`, `TopProviderTable`
- **Operations & Moderation:** `RecentBookingTable`, `DocumentReviewTable` (provider verification), `CurrentUsersConversations`
- **State Slices (`src/features/`):** `authSlice`, `bookingSlice`, `customerSlice`, `dashboardSlice`, `serviceSlice` (persisted via `redux-persist`)

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js · React · TypeScript |
| **Backend as a Service** | Appwrite (`appwrite` & `node-appwrite`) |
| **State Management** | Redux Toolkit · Redux Persist |
| **UI & Tables** | Tailwind CSS · Radix UI · TanStack React Table · Lucide & React Icons |
| **Forms & Charts** | React Hook Form · Zod · Recharts |

---

## Project Structure

```text
src/
├── app/
│   ├── (authenticatedRoutes)/  # Protected admin views
│   └── (route)/                # Public / auth routes
├── components/                 # Charts, tables, modals, ui primitives
├── constants/                  # Shared constants
├── contexts/                   # Context providers
├── features/                   # Redux Toolkit slices
├── hooks/                      # Custom hooks
├── interfaces/                 # Domain interfaces
├── lib/                        # Shared helpers
├── services/                   # Appwrite API service wrappers
└── appwrite-config.ts          # Appwrite configuration
```

---

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build & start production server
npm run build
npm start
```

Set your Appwrite environment variables before starting the app.
