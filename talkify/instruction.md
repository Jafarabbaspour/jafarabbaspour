# Talkify – Website Template Design Requirements

## 1. Project Overview

Design and develop a complete, modern, professional, and responsive website template for **Talkify**, an online communication and virtual meeting platform.

Talkify provides users with the ability to communicate, collaborate, and interact online through features such as:

- Online video and audio meetings
- Creating and managing virtual meeting rooms
- Instant messaging and meeting chat
- Screen sharing
- Scheduling online meetings
- Private and group meetings
- Online webinars and large virtual events
- Meeting links and invitations
- User and participant management
- Meeting history and recordings
- Online collaboration and communication tools

The platform is designed for different types of users and organizations, including:

- Educational institutions and training centers
- Businesses and companies
- Remote teams
- Consultants and coaches
- Freelancers
- Individuals
- Organizations hosting webinars and online events

> **Important:** Talkify must not look like a website exclusively designed for online education. Its branding and overall design should represent a comprehensive online communication platform.

The website must include both the public-facing website and a complete authenticated user panel.

The project is a UI template. Focus on implementing the complete frontend experience, reusable components, realistic sample data, and functional frontend interactions. Do not assume that backend APIs or real authentication services are available.

## 2. Design Direction and Visual Identity

Create a premium SaaS-style design inspired by modern international software products.

The design should communicate:

- Professionalism
- Trust
- Simplicity
- Collaboration
- Connectivity
- Productivity
- Modern technology

### Design characteristics

1. Use a clean, modern, minimal, and professional interface.
2. Avoid excessive gradients, unnecessary decorations, and overly complex layouts.
3. Use consistent spacing, typography, border radiuses, shadows, and component sizes.
4. Use a visually appealing color palette suitable for a professional communication platform.
5. The primary brand color should be distinctive and consistently used throughout the website.
6. Use subtle gradients only where they improve the visual experience.
7. Use modern icons with consistent stroke weight and visual style.
8. Use realistic illustrations, interface previews, and product mockups where appropriate.
9. Avoid generic stock-photo-heavy layouts.
10. The interface should feel like a real, established SaaS product rather than a generic HTML template.

### Brand identity

**Brand name:** Talkify

The brand should communicate online communication, interaction, and collaboration.

Create a simple and recognizable logo treatment using the Talkify name and an appropriate visual symbol.

The logo must work in:

- Light backgrounds
- Dark backgrounds
- Desktop navigation
- Mobile navigation
- User panel sidebar

## 3. Language, Direction, and Typography

1. The primary language of the entire website is Persian (Farsi).
2. All pages must use a Right-to-Left (RTL) layout.
3. All HTML documents must use `lang="fa"` and `dir="rtl"`.
4. The mandatory font for the entire website is **IRANYekanX**.
5. Do not use any alternative fonts, including Vazirmatn, Arial, or Bootstrap default fonts.
6. IRANYekanX must be consistently applied to all website elements, including headings, paragraphs, buttons, forms, navigation menus, tables, and other UI components.
7. Use Bootstrap 5 RTL styles (`bootstrap.rtl.min.css`).
8. All layouts, margins, paddings, alignments, icons, dropdowns, navigation menus, and other UI elements must be properly adapted for RTL.
9. Prefer CSS logical properties such as `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, and `text-align: start` instead of hardcoded left/right properties.
10. Numbers, dates, email addresses, URLs, and other LTR content must remain readable and correctly displayed within the RTL layout.
11. The overall design must feel naturally designed for Persian-speaking users, not like an LTR website that has simply been mirrored.
12. The font must be loaded locally using `@font-face`, without relying on external font services or CDNs.

## 4. Light Mode and Dark Mode

The entire website and user panel must support both Light Mode and Dark Mode.

### Requirements

1. Provide a visible theme toggle in the public website header.
2. Provide a theme toggle in the user panel.
3. Both themes must be designed independently and carefully.
4. Do not implement Dark Mode simply by applying a CSS filter or inverting colors.
5. Define consistent design tokens using CSS variables.
6. All components, including cards, forms, dropdowns, modals, tables, navigation menus, sidebars, tooltips, and buttons must support both themes.
7. Maintain sufficient contrast and readability in both modes.
8. Save the user's theme preference using `localStorage`.
9. On subsequent visits, restore the previously selected theme.
10. Respect the operating system's preferred color scheme when the user has not selected a theme manually.
11. Theme switching should happen smoothly without disruptive flashing or layout changes.

The Light Mode and Dark Mode must both look polished and production-ready.

## 5. Responsive Design

The entire template must be fully responsive.

Design and test the interface for:

- Large desktop screens
- Standard desktop screens
- Tablets
- Mobile phones

### Requirements

1. All pages must have responsive layouts.
2. Public navigation must transform into a suitable mobile navigation menu.
3. User panel sidebar must have an appropriate mobile behavior.
4. Tables must remain usable on smaller screens.
5. Forms, dialogs, dropdowns, and cards must adapt to mobile layouts.
6. Avoid horizontal overflow.
7. Meeting controls must remain accessible and usable on mobile devices.
8. Maintain consistent spacing and visual hierarchy across screen sizes.

## 6. Public Website Pages

Create the following public-facing pages.

### 6.1. Homepage

The homepage is the most important marketing page.

It must clearly communicate what Talkify does and encourage visitors to create an account or start an online meeting.

Recommended sections:

1. Header and navigation
2. Hero section
3. Main product illustration or realistic meeting interface preview
4. Primary and secondary call-to-action buttons
5. Platform features
6. How Talkify works
7. Use cases
8. Meeting and collaboration capabilities
9. Benefits for organizations and businesses
10. Benefits for educational institutions
11. Security and privacy section
12. Frequently asked questions
13. Final call-to-action
14. Footer

The hero section should include a compelling headline, a concise description, and clear action buttons.

Suggested CTA labels:

- شروع رایگان
- ایجاد جلسه
- مشاهده امکانات

Avoid presenting Talkify as an educational product only.

### 6.2. Features Page

Create a dedicated page explaining the platform's features.

Include feature sections or cards for:

- Video meetings
- Audio meetings
- Screen sharing
- Meeting chat
- Meeting rooms
- Scheduled meetings
- Private meetings
- Group meetings
- Webinars
- Meeting invitations
- Participant management
- Meeting recordings
- Meeting history
- Mobile compatibility

Each feature should have an appropriate icon, title, description, and visual representation where useful.

### 6.3. Use Cases Page

Create a page showing how different audiences can use Talkify.

Include:

- Educational institutions
- Companies and organizations
- Remote teams
- Online consultants
- Freelancers
- Webinars and online events
- Personal meetings

Each use case should have its own description and appropriate visual treatment.

### 6.4. Pricing Page

Create a professional pricing page.

Include multiple pricing cards with:

- Plan name
- Price
- Billing period
- Feature list
- Meeting capacity
- Available features
- Primary CTA

Use realistic sample pricing data.

Make the recommended plan visually distinguishable.

Include a comparison table and FAQ section.

Do not assume the actual pricing model is finalized. Use editable sample content.

### 6.5. About Us Page

Include:

- Introduction to Talkify
- Mission and vision
- Platform philosophy
- Main benefits
- Contact CTA

### 6.6. Contact Us Page

Include:

- Contact information
- Contact form
  - Name
  - Email
  - Subject
  - Message
  - Submit button

Use realistic placeholder content.

### 6.7. FAQ Page

Create a searchable FAQ page with categorized questions and expandable answers.

Possible categories:

- Getting Started
- Meetings
- Meeting Rooms
- Audio and Video
- Screen Sharing
- Webinars
- Account and Security
- Plans and Payments

## 7. Help Center and Help Article Details

A complete Help Center is required.

The Help Center must be a separate section of the website, not just an FAQ section.

### 7.1. Help Center Homepage

Include:

1. Help Center header
2. Large search box
3. Popular help topics
4. Category cards
5. Frequently visited articles
6. Recently updated articles
7. Contact support section

Suggested help categories:

- Getting Started
- Account Management
- Creating Meetings
- Joining Meetings
- Meeting Rooms
- Audio and Video Settings
- Screen Sharing
- Chat and Messaging
- Scheduling Meetings
- Webinars
- Recordings
- Security and Privacy
- Billing and Subscription
- Troubleshooting

### 7.2. Help Category Page

Each category should have its own page.

Include:

- Category title
- Category description
- Search within category
- Article list
- Article descriptions
- Breadcrumb navigation

### 7.3. Help Article Details Page

Create a complete article detail page.

The layout should include:

- Breadcrumb navigation
- Article title
- Short description
- Last updated date
- Estimated reading time
- Main article content
- Table of contents
- Related articles
- Previous and next article navigation
- "Was this article helpful?" section
- Yes / No feedback buttons
- Contact support CTA

The article content should support:

- Headings
- Paragraphs
- Ordered and unordered lists
- Images
- Screenshots
- Videos or embedded media placeholders
- Notes
- Warnings
- Step-by-step instructions

The article page must be highly readable and comfortable for long-form Persian content.

## 8. Authentication Pages

Create the following authentication pages:

1. Login
2. Register
3. Forgot Password
4. Reset Password
5. Email Verification
6. Successful Registration / Welcome Page

Requirements:

- Clean and minimal design
- Consistent Talkify branding
- Proper RTL form layouts
- Input validation states
- Password visibility toggle
- Loading states
- Error messages
- Success messages
- Remember Me checkbox
- Password recovery link
- Links between login and registration pages

Use realistic Persian placeholder text.

## 9. User Panel

A complete, modern, and functional user panel is required.

The user panel is a major part of the project and must receive the same design attention as the public website.

It should feel like a professional SaaS dashboard.

### 9.1. User Panel Layout

The main layout should include:

- Sidebar navigation
- Top navigation bar
- Main content area
- User profile dropdown
- Notifications
- Theme toggle
- Breadcrumbs where appropriate

The sidebar should support:

- Expanded state
- Collapsed state on desktop
- Appropriate mobile behavior

The layout must work correctly in both Light Mode and Dark Mode.

### 9.2. Dashboard

Create a comprehensive dashboard showing an overview of the user's activity.

Include summary cards such as:

- Total meetings
- Meetings held this month
- Upcoming meetings
- Total meeting duration
- Total participants
- Available recording storage

Additional sections:

- Upcoming meetings
- Recent meetings
- Recent activity
- Quick actions
- Meeting statistics chart
- Frequently used meeting rooms

Quick actions should include:

- Create instant meeting
- Schedule a meeting
- Join a meeting
- Create a meeting room
- Start a webinar

Use realistic sample data.

### 9.3. Meetings Management

Create a dedicated meetings section.

Include:

- All meetings
- Upcoming meetings
- Past meetings
- Canceled meetings

Each meeting item should display:

- Meeting title
- Meeting date
- Start time
- Duration
- Number of participants
- Meeting status
- Meeting type

Available actions:

- View details
- Join meeting
- Copy invitation link
- Edit meeting
- Cancel meeting
- Delete meeting

Include search, filters, sorting, and pagination where appropriate.

### 9.4. Create / Schedule Meeting

Create a dedicated meeting creation page or modal.

Fields:

- Meeting title
- Description
- Meeting type
- Date
- Start time
- Duration
- Participant settings
- Password protection
- Waiting room option
- Recording option
- Participant permissions

Include:

- Create meeting
- Save as draft
- Cancel

Provide a separate option for starting an instant meeting without scheduling.

### 9.5. Meeting Details Page

Create a dedicated meeting details page.

Include:

- Meeting title
- Meeting description
- Date and time
- Meeting duration
- Meeting link
- Meeting password, if applicable
- Participants
- Invitation options
- Meeting status
- Edit and cancel actions

Include a clear primary action to join the meeting.

### 9.6. Meeting Rooms

Create a section for managing permanent or reusable meeting rooms.

Include:

- Room list
- Room name
- Room description
- Room link
- Access settings
- Participant capacity
- Room status
- Last activity

Actions:

- Create room
- Edit room
- Delete room
- Copy room link
- Enter room
- Manage access settings

### 9.7. Webinars

Create a dedicated webinar management section.

Include:

- Webinar list
- Upcoming webinars
- Past webinars
- Webinar details
- Registration information
- Participant statistics
- Webinar creation form

### 9.8. Recordings

Create a recordings management page.

Include:

- Recording title
- Related meeting
- Recording date
- Duration
- File size
- Processing status

Actions:

- Play recording
- Download
- Copy link
- Delete

Use a realistic video-player placeholder in the recording detail view.

### 9.9. Participants and Contacts

Create a contact management section.

Include:

- Contact list
- Name
- Email
- Profile image or avatar
- Last interaction
- Search and filtering

Actions:

- Add contact
- Edit contact
- Delete contact
- Invite contact to meeting

### 9.10. Messages and Chat

Create a messaging interface.

Include:

- Conversation list
- Search conversations
- User avatars
- Last message
- Message timestamps
- Unread message indicators
- Chat details panel

The conversation view should include:

- Message bubbles
- Text input
- Send button
- Attachment button placeholder
- Message timestamps

The design should be suitable for both desktop and mobile.

### 9.11. Notifications

Create a notification center.

Include:

- Meeting invitations
- Upcoming meeting reminders
- Meeting updates
- Participant notifications
- System announcements

Support:

- Read / unread states
- Mark all as read
- Notification filtering
- Notification timestamps

### 9.12. Subscription and Billing

Create a billing section.

Include:

- Current subscription
- Current plan
- Plan features
- Subscription expiration
- Upgrade / change plan CTA
- Payment history
- Invoices
- Billing information

Use sample data.

### 9.13. Profile and Account Settings

Create a complete settings area.

Include:

**Profile**

- Full name
- Profile image
- Email
- Phone number
- Biography

**Security**

- Change password
- Active sessions
- Logout from other devices
- Two-factor authentication UI placeholder

**Preferences**

- Language
- Theme
- Notification preferences
- Time zone

**Meeting Settings**

- Default microphone settings
- Default camera settings
- Default meeting permissions
- Default recording settings

### 9.14. Support Tickets

Create a support section.

Include:

- Ticket list
- Ticket subject
- Ticket ID
- Creation date
- Last update
- Status
- Priority

Create a ticket detail page with:

- Conversation history
- Messages
- Attachments placeholder
- Reply form
- Ticket status

## 10. Meeting Interface

The actual meeting interface is one of Talkify's most important product experiences.

Create a dedicated meeting page with a professional video-conferencing layout.

The interface should include:

- Main video area
- Participant video tiles
- Participant names
- Active speaker indication
- Microphone status
- Camera status
- Screen sharing state
- Meeting duration
- Participant count

Meeting control toolbar:

- Toggle microphone
- Toggle camera
- Share screen
- Open chat
- View participants
- Start / stop recording
- More options
- Leave meeting

Additional panels:

- Chat sidebar
- Participants sidebar
- Meeting information
- Settings panel

Requirements:

1. Design the meeting interface primarily for desktop, while ensuring mobile usability.
2. Meeting controls must be clearly visible and accessible.
3. Use distinct visual states for active and inactive controls.
4. Include realistic sample participant tiles and avatars.
5. Include a screen-sharing presentation state.
6. Include a waiting room or pre-join screen.
7. Include microphone and camera device selection UI.
8. Include a meeting-ended state.

The meeting interface should feel like a real video-conferencing application, not an ordinary dashboard page.

## 11. Reusable Components and Design System

Build reusable UI components and maintain a consistent design system.

Required components include:

- Public header
- Public footer
- User panel sidebar
- User panel topbar
- Buttons
- Icon buttons
- Cards
- Statistics cards
- Tables
- Data filters
- Search inputs
- Dropdown menus
- Tabs
- Badges
- Modals
- Confirmation dialogs
- Tooltips
- Toast notifications
- Pagination
- Breadcrumbs
- Form controls
- Empty states
- Loading states
- Error states
- Success states
- Avatars
- Status indicators

Define reusable CSS variables for:

- Primary colors
- Secondary colors
- Backgrounds
- Surface colors
- Text colors
- Borders
- Shadows
- Border radiuses
- Spacing
- Typography sizes

All components must support both Light Mode and Dark Mode.

## 12. Interaction and Frontend Functionality

The template must not be a collection of static screenshots.

Implement meaningful frontend interactions wherever possible.

Examples:

- Light / Dark Mode toggle
- Responsive navigation
- Sidebar collapse and expansion
- Dropdown menus
- Tabs
- Modals
- Search interfaces
- Filters
- Form validation
- Password visibility toggle
- Notifications dropdown
- Copy meeting link
- Expandable FAQ items
- Help Center search UI
- Table sorting and pagination
- Toast notifications
- Profile dropdown
- Meeting creation forms
- Meeting interface control states

Use realistic sample data to demonstrate the interface.

If an operation requires a backend, implement a frontend-only simulation and clearly separate it from real backend functionality.

Do not create fake backend integrations or claim that actual video calls, recording, payments, or messaging work without backend support.

## 13. Technical and Implementation Requirements

1. First inspect the existing project structure and technologies.
2. Follow the existing project architecture and conventions.
3. Reuse existing libraries and assets whenever appropriate.
4. Avoid unnecessary dependencies.
5. Use clean, maintainable, reusable code.
6. Avoid duplicating components and styles.
7. Keep CSS organized and maintainable.
8. Use semantic HTML.
9. Ensure accessibility for interactive elements.
10. Use appropriate Persian sample content throughout the website.
11. Avoid placeholder text such as Lorem Ipsum.
12. Use consistent naming conventions.
13. Ensure that all internal navigation links work.
14. Ensure that all requested pages are actually implemented.
15. Do not leave major sections as empty placeholders.
16. Use local assets whenever possible.
17. Do not rely on external font services or CDNs for IRANYekanX.

If the existing project already defines a technology stack, use it instead of introducing a new one.

## 14. Final Deliverables and Quality Checklist

The final result must include:

- Complete public website
- Homepage
- Features page
- Use Cases page
- Pricing page
- About Us page
- Contact Us page
- FAQ page
- Help Center homepage
- Help category page
- Help article details page
- Authentication pages
- Complete user panel
- Dashboard
- Meeting management
- Meeting creation and scheduling
- Meeting details
- Meeting rooms
- Webinars
- Recordings
- Contacts
- Messages and chat
- Notifications
- Subscription and billing
- Profile and settings
- Support tickets
- Meeting interface
- Light Mode
- Dark Mode
- Responsive layouts

### Final quality requirements

1. All pages must share a consistent visual identity.
2. All pages must work correctly in RTL.
3. All pages must support Light Mode and Dark Mode.
4. The user panel must feel like a complete SaaS product.
5. The meeting interface must receive special attention.
6. Help Center and article details must be fully designed.
7. Mobile layouts must be carefully implemented.
8. All major frontend interactions must work.
9. No broken links or incomplete navigation.
10. No major page should be omitted.

> **Important final instruction:** Prioritize design quality, consistency, and completeness over simply creating a large number of pages. The result should look like a polished, production-ready SaaS platform that could realistically compete with established online meeting and communication services.
