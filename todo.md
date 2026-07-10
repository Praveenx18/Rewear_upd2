# ReWear Project TODO

## Database & Backend
- [x] Design and create database schema (users, items, swaps, notifications tables)
- [x] Run migration to create tables in database
- [x] Implement server-side query helpers in db.ts
- [x] Implement tRPC routers for all features (items, swaps, admin, notifications)

## Theme & Global Styles
- [x] Configure eco-friendly color palette (Sage Green, Forest Green, Off-White/Cream)
- [x] Add Google Fonts for typography
- [x] Set up global CSS theme variables

## Landing Page
- [x] Hero section with platform introduction
- [x] Three CTAs: "Start Swapping", "Browse Items", "List an Item"
- [x] Featured items carousel
- [x] Navigation header

## Browse & Search Items
- [x] Browse page with item grid/listing
- [x] Search functionality
- [x] Filter by category, type, size, and condition
- [x] Search bar in navigation

## Item Detail Page
- [x] Image gallery for item photos
- [x] Full item description
- [x] Uploader info section
- [x] Item availability status
- [x] "Swap Request" button
- [x] "Redeem via Points" button

## Add New Item Page
- [x] Image upload functionality
- [x] Form fields: title, description, category, type, size, condition, tags
- [x] Submit and list item flow

## User Dashboard
- [x] Profile details section
- [x] Points balance display
- [x] Uploaded items overview
- [x] Ongoing swaps list
- [x] Completed swaps list

## Swap Request System
- [x] Propose direct swaps
- [x] Redeem items using points
- [x] Swap acceptance/rejection flow
- [x] Swap status tracking

## Point-Based Redemption System
- [x] Award points when user lists an item
- [x] Deduct points when redeeming an item
- [x] Points display in dashboard

## Admin Panel
- [x] Moderate and approve/reject item listings
- [x] Remove inappropriate or spam items
- [x] Lightweight oversight dashboard with stats

## Notifications
- [x] In-app notifications for swap request accepted/rejected
- [x] In-app notifications for new swap request received
- [ ] Email notifications (via Manus notification API)

## Polish & Testing
- [x] Add Framer Motion animations (scroll animations, transitions)
- [x] Write unit tests for server logic
- [x] Visual verification and responsive design check
- [x] Final checkpoint
## Gap Fixes
- [x] Show all three CTAs on landing page regardless of auth state
- [x] Add type filter to browse page
- [x] Make gallery thumbnails selectable in item detail page
- [x] Fix points logic: deduct from requester, not owner on completion
- [x] Fix admin stats to show true approved count
- [x] Improve add-item upload reliability with error handling
