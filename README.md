# Design Checklist Reference Guide

> A comprehensive design checklist resource based on [checklist.design](https://www.checklist.design/) for building reliable, clean, and consistent user interfaces. This document consolidates all checklist items so you can reference them directly without visiting external links.

---

## Table of Contents

- [Overview](#overview)
- [Components](#components)
- [User Flows](#user-flows)
- [Website Pages](#website-pages)
- [Brand Elements](#brand-elements)
- [Topics](#topics)
- [Quick Reference](#quick-reference)

---

## Overview

This document serves as a comprehensive reference guide for design best practices. Components are the essential building blocks that, when systemized, become powerful at scale. Flows map out how users move through multiple steps, and these checklists help you think through different states and scenarios.

**Key Principles:**
- Consistency across all elements
- Accessibility for all users
- Clear visual hierarchy
- Responsive design
- User-centered approach

---

## Components

### 🔘 Button

**Purpose**: Triggers actions or navigations

**Checklist:**
- [ ] Use clear and descriptive labels indicating the action
- [ ] Ensure buttons have appropriate size and padding for touch targets (minimum 44x44px)
- [ ] Provide distinct styling for primary, secondary, and tertiary actions
- [ ] Design for all states:
  - [ ] Default/resting state
  - [ ] Hover state with visual feedback
  - [ ] Active/pressed state
  - [ ] Disabled state with reduced opacity
  - [ ] Loading state with spinner/progress indicator
  - [ ] Focus state for keyboard navigation
- [ ] Ensure sufficient color contrast (WCAG AA: 4.5:1 for text)
- [ ] Maintain consistent spacing and alignment with other elements
- [ ] Make buttons keyboard accessible (Tab, Enter, Space keys)
- [ ] Add appropriate ARIA labels when using icon-only buttons
- [ ] Avoid using too many button variations on a single page
- [ ] Consider button placement in mobile views

### 📝 Input Field

**Purpose**: Allows users to enter data

**Checklist:**
- [ ] Provide clear, descriptive labels above or beside each field
- [ ] Use appropriate input types (email, password, number, tel, date, etc.)
- [ ] Include placeholder text as examples, not as replacements for labels
- [ ] Design for all states:
  - [ ] Default/empty state
  - [ ] Focus state with clear indicator
  - [ ] Filled state
  - [ ] Error state with red border/icon
  - [ ] Success state (when applicable)
  - [ ] Disabled state
- [ ] Implement real-time validation where appropriate
- [ ] Display clear, specific error messages near the field
- [ ] Ensure sufficient padding for easy text entry
- [ ] Make fields appropriately sized for expected content
- [ ] Ensure keyboard navigation works properly
- [ ] Add autocomplete attributes where appropriate
- [ ] Support password managers for password fields
- [ ] Provide "show/hide password" toggle for password inputs
- [ ] Ensure fields are accessible with proper ARIA attributes
- [ ] Consider mobile keyboard types (numeric, email, etc.)

### 🎴 Card

**Purpose**: Groups related information in a container

**Checklist:**
- [ ] Establish clear hierarchy of information within the card
- [ ] Use consistent padding across all cards (typically 16-24px)
- [ ] Maintain consistent spacing between cards
- [ ] Use shadows or borders to distinguish cards from background
- [ ] Ensure cards are responsive and adapt to screen sizes
- [ ] Make the entire card clickable if it's interactive
- [ ] Provide hover state for interactive cards
- [ ] Keep content concise and scannable
- [ ] Use high-quality images when including visuals
- [ ] Ensure proper contrast for text on images
- [ ] Include clear call-to-action when needed
- [ ] Avoid overloading cards with too much information
- [ ] Maintain consistent styling across similar card types
- [ ] Consider loading states for dynamic content

### 🗂️ Table

**Purpose**: Displays structured data in rows and columns

**Checklist:**
- [ ] Provide clear, descriptive headers for each column
- [ ] Ensure consistent alignment (left for text, right for numbers)
- [ ] Implement sorting functionality for appropriate columns
- [ ] Add filtering options for large datasets
- [ ] Include pagination for tables with many rows
- [ ] Provide search functionality when needed
- [ ] Use zebra striping or row borders for readability
- [ ] Highlight rows on hover for easier scanning
- [ ] Make tables responsive (consider card view for mobile)
- [ ] Allow column resizing when applicable
- [ ] Support row selection with checkboxes if needed
- [ ] Display loading states for dynamic data
- [ ] Show empty states with helpful messaging
- [ ] Ensure tables are accessible with proper markup
- [ ] Consider sticky headers for long tables
- [ ] Provide export functionality when appropriate

### 🎠 Carousel

**Purpose**: Displays multiple items in a scrollable view

**Checklist:**
- [ ] Provide clear, visible navigation controls (arrows)
- [ ] Include pagination indicators (dots/numbers)
- [ ] Ensure each slide is accessible via keyboard
- [ ] Avoid auto-advancing slides without user control
- [ ] If auto-advancing, provide pause/play controls
- [ ] Ensure smooth transitions between slides
- [ ] Support touch gestures (swipe) on mobile devices
- [ ] Display how many slides are in the carousel
- [ ] Provide descriptive alt text for images
- [ ] Ensure carousel works without JavaScript
- [ ] Make navigation controls large enough for touch
- [ ] Consider performance with many slides
- [ ] Test with various content lengths

### ☑️ Checkbox

**Purpose**: Allows multiple selections from a list

**Checklist:**
- [ ] Make checkboxes large enough for easy interaction (minimum 24x24px)
- [ ] Provide clear labels adjacent to each checkbox
- [ ] Make the label clickable to toggle the checkbox
- [ ] Design for all states:
  - [ ] Unchecked
  - [ ] Checked with visible checkmark
  - [ ] Indeterminate (for partial selections)
  - [ ] Disabled
  - [ ] Focus state for keyboard navigation
- [ ] Group related checkboxes together logically
- [ ] Use "Select All" option for lists when appropriate
- [ ] Ensure sufficient contrast for visibility
- [ ] Maintain consistent spacing between checkboxes
- [ ] Support keyboard navigation (Tab, Space keys)
- [ ] Provide proper ARIA attributes for accessibility

### 🔘 Radio Button

**Purpose**: Allows single selection from a set of options

**Checklist:**
- [ ] Ensure radio buttons are grouped logically
- [ ] Provide clear labels for each option
- [ ] Make the label clickable to select the radio button
- [ ] Design for all states:
  - [ ] Unselected
  - [ ] Selected with visible indicator
  - [ ] Disabled
  - [ ] Focus state
- [ ] Always have one option pre-selected when there's a default
- [ ] Ensure only one option can be selected at a time within a group
- [ ] Provide sufficient spacing between options
- [ ] Ensure keyboard navigation works (arrow keys to switch)
- [ ] Use radio buttons for 2-5 options (dropdowns for more)

### 🎚️ Toggle/Switch

**Purpose**: Toggles between two states (on/off)

**Checklist:**
- [ ] Clearly indicate the current state (on/off)
- [ ] Provide immediate visual feedback on interaction
- [ ] Include labels to describe what the toggle controls
- [ ] Show the result of toggling (don't require confirmation)
- [ ] Design for all states:
  - [ ] Off state
  - [ ] On state with distinct color/position
  - [ ] Disabled state
  - [ ] Focus state
- [ ] Use for binary choices with immediate effect
- [ ] Avoid using for actions that require confirmation
- [ ] Ensure sufficient size for touch interactions
- [ ] Make keyboard accessible (Space to toggle)
- [ ] Consider whether toggle or checkbox is more appropriate

### 🎛️ Slider

**Purpose**: Selects a value from a range

**Checklist:**
- [ ] Provide clear labels for minimum and maximum values
- [ ] Display the current value dynamically
- [ ] Ensure the slider handle is easy to grab
- [ ] Design for all states:
  - [ ] Default
  - [ ] Dragging/active
  - [ ] Disabled
  - [ ] Focus state
- [ ] Make keyboard accessible (arrow keys to adjust)
- [ ] Consider adding input field for precise values
- [ ] Use appropriate step increments
- [ ] Show the filled/unfilled track clearly
- [ ] Ensure slider works on touch devices
- [ ] Consider dual handles for range selection
- [ ] Provide sufficient touch target size

### 🎭 Modal/Dialog

**Purpose**: Displays content in an overlay requiring user interaction

**Checklist:**
- [ ] Include a clear, descriptive title
- [ ] Provide multiple ways to close:
  - [ ] Close button (X) in top corner
  - [ ] "Cancel" button in footer
  - [ ] ESC key
  - [ ] Clicking outside (optional, consider carefully)
- [ ] Trap focus within the modal while open
- [ ] Return focus to trigger element when closed
- [ ] Use semi-transparent overlay to dim background
- [ ] Ensure modal is centered and responsive
- [ ] Keep content concise and relevant
- [ ] Provide clear primary and secondary actions
- [ ] Prevent background scrolling when modal is open
- [ ] Design for small screens (full-screen on mobile)
- [ ] Ensure accessibility with proper ARIA roles
- [ ] Consider loading states for dynamic content
- [ ] Avoid modal-within-modal patterns
- [ ] Provide confirmation for destructive actions

### 💬 Toast/Notification

**Purpose**: Provides brief feedback about an operation

**Checklist:**
- [ ] Use distinct colors for different types:
  - [ ] Success (green)
  - [ ] Error (red)
  - [ ] Warning (yellow/orange)
  - [ ] Info (blue)
- [ ] Keep messages clear and concise
- [ ] Auto-dismiss after appropriate time (4-6 seconds)
- [ ] Provide close button for manual dismissal
- [ ] Position consistently (typically top-right or bottom-center)
- [ ] Stack multiple toasts logically
- [ ] Ensure toasts don't block important content
- [ ] Make toasts accessible to screen readers
- [ ] Consider action buttons for undo/retry
- [ ] Avoid using for critical information
- [ ] Ensure sufficient contrast for readability
- [ ] Animate in/out smoothly

### 🧭 Navigation

**Purpose**: Facilitates movement between sections/pages

**Checklist:**
- [ ] Keep navigation structure logical and intuitive
- [ ] Highlight the current page/section clearly
- [ ] Ensure navigation is consistent across the site
- [ ] Make all links descriptive and meaningful
- [ ] Provide visual feedback on hover
- [ ] Design for mobile (hamburger menu or alternative)
- [ ] Consider sticky/fixed navigation for long pages
- [ ] Ensure keyboard navigation works properly
- [ ] Provide skip navigation link for accessibility
- [ ] Limit main navigation items (5-7 max)
- [ ] Use dropdowns sparingly for sub-navigation
- [ ] Include search functionality when appropriate
- [ ] Maintain sufficient contrast for text
- [ ] Consider breadcrumbs for deep hierarchies
- [ ] Test with long navigation labels

### 🗂️ Tabs

**Purpose**: Organizes content into separate views

**Checklist:**
- [ ] Clearly indicate the active tab
- [ ] Ensure tabs are large enough for interaction
- [ ] Provide visual feedback on hover
- [ ] Make tabs keyboard accessible (arrow keys to switch)
- [ ] Keep tab labels concise and descriptive
- [ ] Limit number of tabs (5-7 max)
- [ ] Consider scrollable tabs for overflow
- [ ] Show loading states when switching tabs
- [ ] Maintain consistent styling across tabs
- [ ] Avoid nesting tabs within tabs
- [ ] Ensure content updates when switching tabs
- [ ] Consider mobile view (scrollable or dropdown)
- [ ] Use proper ARIA roles for accessibility

### 💡 Tooltip

**Purpose**: Provides additional information on hover/focus

**Checklist:**
- [ ] Keep tooltip content concise
- [ ] Display on hover and focus
- [ ] Position tooltip to avoid obscuring content
- [ ] Use arrows to point to the associated element
- [ ] Ensure tooltips are readable with sufficient contrast
- [ ] Don't use for critical information
- [ ] Avoid tooltips on touch devices (consider alternatives)
- [ ] Add slight delay before showing (300-500ms)
- [ ] Make dismissible or auto-hide
- [ ] Ensure accessibility for keyboard users
- [ ] Don't put interactive content in tooltips
- [ ] Test with long tooltip text

### 🔄 Loading Indicator

**Purpose**: Indicates ongoing process

**Checklist:**
- [ ] Use appropriate type:
  - [ ] Spinner for indefinite waits
  - [ ] Progress bar for determinate processes
  - [ ] Skeleton screens for content loading
- [ ] Position loading indicator prominently
- [ ] Ensure sufficient size and contrast
- [ ] Provide descriptive text when helpful ("Loading...", "Saving...")
- [ ] Show percentage for determinate progress
- [ ] Ensure accessibility with proper ARIA attributes
- [ ] Consider animation performance
- [ ] Avoid blocking entire interface unnecessarily
- [ ] Provide timeout handling for failures
- [ ] Use skeleton screens to reduce perceived wait time

### 🔍 Search Bar

**Purpose**: Allows users to find content

**Checklist:**
- [ ] Make search prominently visible
- [ ] Provide clear placeholder text
- [ ] Include magnifying glass icon
- [ ] Show search suggestions/autocomplete when appropriate
- [ ] Highlight matching text in results
- [ ] Display recent searches when applicable
- [ ] Provide clear way to clear search input
- [ ] Show search results count
- [ ] Handle no results gracefully with suggestions
- [ ] Ensure keyboard shortcuts work (Cmd/Ctrl+K, Cmd/Ctrl+F)
- [ ] Make mobile-friendly with appropriate keyboard
- [ ] Implement search filters when needed
- [ ] Show loading state while searching
- [ ] Maintain search query in URL when appropriate

### 🎖️ Badge

**Purpose**: Displays small status descriptors

**Checklist:**
- [ ] Use contrasting colors for visibility
- [ ] Keep text short (ideally 1-3 characters)
- [ ] Position consistently relative to parent elements
- [ ] Ensure badges are distinguishable from other elements
- [ ] Use different colors for different badge types
- [ ] Ensure sufficient contrast for readability
- [ ] Consider using "+99" for large numbers
- [ ] Make badges accessible with proper labeling
- [ ] Avoid overusing badges
- [ ] Ensure badges work at small sizes

### 👤 Avatar

**Purpose**: Represents users or entities visually

**Checklist:**
- [ ] Use high-quality, appropriately sized images
- [ ] Maintain consistent sizing across application
- [ ] Provide fallback for missing images:
  - [ ] User initials
  - [ ] Default icon
  - [ ] Placeholder image
- [ ] Ensure avatars are circular or consistently shaped
- [ ] Maintain appropriate contrast with background
- [ ] Support different sizes (small, medium, large)
- [ ] Consider status indicators (online/offline badge)
- [ ] Provide hover state for interactive avatars
- [ ] Ensure accessibility with alt text
- [ ] Optimize image loading and caching

### 🎯 Icon

**Purpose**: Visual representation of actions/concepts

**Checklist:**
- [ ] Use simple, recognizable icons
- [ ] Maintain consistent style across all icons
- [ ] Ensure icons are appropriately sized (16px, 24px, 32px)
- [ ] Provide sufficient contrast with background
- [ ] Use icons consistently throughout the app
- [ ] Pair icons with text labels when meaning isn't obvious
- [ ] Ensure icons are accessible (use proper ARIA labels)
- [ ] Design for all states (hover, active, disabled)
- [ ] Use vector format (SVG) for scalability
- [ ] Consider cultural differences in icon meaning
- [ ] Test icon recognition with users
- [ ] Provide interactive feedback (hover effects)

### 🎪 Banner

**Purpose**: Displays important messages prominently

**Checklist:**
- [ ] Use for important, time-sensitive information
- [ ] Provide clear, concise messaging
- [ ] Include appropriate dismiss option
- [ ] Use distinct colors for different banner types
- [ ] Position prominently (typically top of page)
- [ ] Ensure banner doesn't obscure critical content
- [ ] Make banner responsive on mobile
- [ ] Include action button when appropriate
- [ ] Ensure accessibility with proper roles
- [ ] Consider persistent vs. dismissible banners
- [ ] Avoid showing multiple banners simultaneously

---

## User Flows

### 🛒 Adding to Cart

**Checklist:**
- [ ] Provide clear "Add to Cart" button with descriptive label
- [ ] Show immediate feedback when item is added:
  - [ ] Success message/toast
  - [ ] Cart icon animation
  - [ ] Updated cart count
- [ ] Display item details before adding (price, size, color, etc.)
- [ ] Allow quantity selection before adding
- [ ] Handle out-of-stock items gracefully
- [ ] Provide option to view cart or continue shopping
- [ ] Show recently added item in cart preview
- [ ] Handle errors (network issues, stock changes)
- [ ] Maintain cart across sessions
- [ ] Make cart easily accessible from all pages
- [ ] Show subtotal in cart icon/preview
- [ ] Provide undo option for accidental additions
- [ ] Support multiple item variants selection

### 🔑 Resetting Password

**Checklist:**
- [ ] Provide easily findable "Forgot Password" link on login page
- [ ] Request only email/username (not password)
- [ ] Validate email format before submission
- [ ] Show confirmation that reset email was sent
- [ ] Send email with secure, time-limited reset link
- [ ] Clearly indicate link expiration time
- [ ] Verify identity before showing password reset form
- [ ] Provide password strength indicator
- [ ] List password requirements clearly:
  - [ ] Minimum length
  - [ ] Required character types
  - [ ] Any restrictions
- [ ] Require password confirmation field
- [ ] Show password visibility toggle
- [ ] Prevent reuse of current password
- [ ] Show clear success message after reset
- [ ] Automatically log in user after successful reset
- [ ] Send confirmation email after password change
- [ ] Invalidate old reset links after successful reset
- [ ] Provide support link if issues occur

### ✅ Verifying Account

**Checklist:**
- [ ] Send verification email immediately after registration
- [ ] Include clear, prominent verification link in email
- [ ] Make verification link time-limited (24-48 hours)
- [ ] Provide option to resend verification email
- [ ] Show clear instructions in verification email
- [ ] Display confirmation page after successful verification
- [ ] Handle expired verification links gracefully
- [ ] Allow users to use account before verification (with limitations)
- [ ] Send reminder emails if account remains unverified
- [ ] Provide alternative verification methods (SMS, phone)
- [ ] Show verification status clearly in account settings
- [ ] Auto-verify when possible (magic links)
- [ ] Handle already-verified accounts appropriately

### 💳 Making a Payment

**Checklist:**
- [ ] Use secure, trusted payment gateway
- [ ] Display clear order summary before payment
- [ ] Show all costs upfront (taxes, shipping, fees)
- [ ] Support multiple payment methods
- [ ] Provide credit card input with:
  - [ ] Card number field with proper formatting
  - [ ] Expiration date field
  - [ ] CVV field with explanation
  - [ ] Cardholder name field
  - [ ] Billing address fields
- [ ] Display accepted card types/icons
- [ ] Validate card information in real-time
- [ ] Show clear, specific error messages
- [ ] Provide loading state during payment processing
- [ ] Never store sensitive card data
- [ ] Show success confirmation after payment
- [ ] Send email receipt immediately
- [ ] Display transaction/order number
- [ ] Provide option to print/download receipt
- [ ] Handle payment failures gracefully
- [ ] Offer to save payment methods for future use
- [ ] Ensure PCI compliance
- [ ] Show security badges/SSL indicators
- [ ] Prevent duplicate submissions

### 📤 Uploading Media

**Checklist:**
- [ ] Clearly indicate supported file types
- [ ] Display maximum file size limits
- [ ] Provide drag-and-drop functionality
- [ ] Allow clicking to browse files
- [ ] Support multiple file upload when appropriate
- [ ] Show preview before uploading
- [ ] Display progress indicator during upload
- [ ] Show upload percentage/speed
- [ ] Provide cancel option during upload
- [ ] Handle upload failures gracefully with retry option
- [ ] Validate file type and size before upload
- [ ] Show clear error messages for invalid files
- [ ] Provide image editing options (crop, rotate, filters)
- [ ] Display thumbnail after successful upload
- [ ] Allow removal/replacement of uploaded files
- [ ] Compress images automatically when appropriate
- [ ] Support webcam/camera capture on supported devices
- [ ] Show remaining upload quota when applicable

### 💾 Saving Changes

**Checklist:**
- [ ] Provide clear "Save" button
- [ ] Show loading state while saving
- [ ] Display success confirmation after save
- [ ] Show error message if save fails with retry option
- [ ] Track unsaved changes
- [ ] Warn before navigating away with unsaved changes
- [ ] Provide auto-save functionality when appropriate
- [ ] Show when last saved (timestamp)
- [ ] Provide undo/redo functionality
- [ ] Disable form during save to prevent duplicate submissions
- [ ] Maintain form state if save fails
- [ ] Provide "Save as Draft" for longer forms
- [ ] Show which fields have changed
- [ ] Validate before allowing save

### ❌ Deleting Account

**Checklist:**
- [ ] Make account deletion option findable but not prominent
- [ ] Clearly explain consequences of deletion:
  - [ ] What data will be deleted
  - [ ] What happens to user content
  - [ ] Whether deletion is reversible
- [ ] Require authentication before deletion
- [ ] Ask for deletion reason (optional feedback)
- [ ] Provide alternatives:
  - [ ] Temporarily disable account
  - [ ] Change privacy settings
  - [ ] Unsubscribe from emails
- [ ] Require explicit confirmation (type "DELETE" or account name)
- [ ] Show final warning before processing
- [ ] Provide option to download user data before deletion
- [ ] Send confirmation email after deletion
- [ ] Handle dependent data appropriately
- [ ] Offer grace period for account recovery
- [ ] Log out user immediately after deletion
- [ ] Comply with data protection regulations (GDPR, etc.)

### ❌ Canceling Subscription

**Checklist:**
- [ ] Make cancellation option accessible but not buried
- [ ] Clearly explain what happens when canceling:
  - [ ] When access ends
  - [ ] What happens to data
  - [ ] How to reactivate
- [ ] Show remaining time in current billing period
- [ ] Offer alternatives:
  - [ ] Pause subscription
  - [ ] Downgrade to free plan
  - [ ] Change billing frequency
- [ ] Ask for cancellation reason (optional)
- [ ] Provide retention offers when appropriate (discount, extended trial)
- [ ] Require confirmation before canceling
- [ ] Process cancellation immediately
- [ ] Send confirmation email
- [ ] Provide easy reactivation process
- [ ] Allow access until end of billing period
- [ ] Offer to export data before cancellation

### 📝 Submitting a Form

**Checklist:**
- [ ] Provide clear labels for all fields
- [ ] Indicate required vs. optional fields
- [ ] Validate inputs in real-time when appropriate
- [ ] Show clear error messages near relevant fields
- [ ] Group related fields logically
- [ ] Use appropriate input types for each field
- [ ] Provide helpful placeholder examples
- [ ] Show progress for multi-step forms
- [ ] Allow saving draft for long forms
- [ ] Disable submit button during processing
- [ ] Show loading state while submitting
- [ ] Display clear success message after submission
- [ ] Provide confirmation number/reference
- [ ] Send confirmation email when appropriate
- [ ] Handle submission errors gracefully
- [ ] Maintain form data if submission fails
- [ ] Prevent duplicate submissions
- [ ] Support keyboard navigation (Tab, Enter)
- [ ] Provide help text/tooltips for complex fields

### ⚠️ Showing Input Error

**Checklist:**
- [ ] Highlight erroneous field with distinct color (typically red)
- [ ] Display error message near the field
- [ ] Make error messages specific and actionable:
  - [ ] Bad: "Invalid input"
  - [ ] Good: "Email must include @ symbol"
- [ ] Show errors at appropriate time:
  - [ ] After user leaves field (onblur)
  - [ ] After form submission
  - [ ] During typing for format validation
- [ ] Provide suggestions for fixing the error
- [ ] Use icons to indicate error state
- [ ] Ensure error messages are accessible to screen readers
- [ ] Clear error when user corrects the field
- [ ] Scroll to first error on form submission
- [ ] Summarize all errors at top of form when submitted
- [ ] Ensure sufficient color contrast for error text
- [ ] Don't rely solely on color to indicate errors

### 💬 Contacting Support

**Checklist:**
- [ ] Make support options easily accessible
- [ ] Provide multiple contact methods:
  - [ ] Email
  - [ ] Live chat
  - [ ] Phone
  - [ ] Help center/FAQ
  - [ ] Contact form
- [ ] Display expected response times clearly
- [ ] Show support hours for real-time channels
- [ ] Provide self-help resources first
- [ ] Collect necessary information:
  - [ ] Name
  - [ ] Email
  - [ ] Subject/category
  - [ ] Description
  - [ ] Attachments (screenshots, etc.)
- [ ] Auto-populate user information when logged in
- [ ] Provide ticket/reference number
- [ ] Send confirmation email with ticket details
- [ ] Allow tracking of support request status
- [ ] Offer FAQ search before submitting
- [ ] Ensure support contact info is accurate
- [ ] Provide urgency/priority options for critical issues

### 🎟️ Entering Promo Code

**Checklist:**
- [ ] Make promo code field easily findable
- [ ] Provide clear label ("Promo Code", "Discount Code", "Coupon")
- [ ] Validate code immediately upon entry or button click
- [ ] Show clear success message when code is valid
- [ ] Display discount amount prominently
- [ ] Update total automatically when code applied
- [ ] Show clear error for invalid codes:
  - [ ] "Code not found"
  - [ ] "Code expired"
  - [ ] "Code not applicable to these items"
- [ ] Allow easy removal of applied code
- [ ] Show expiration date when code is applied
- [ ] Handle case-insensitivity for codes
- [ ] Trim whitespace from input
- [ ] Support multiple codes if applicable
- [ ] Prevent code stacking if not allowed
- [ ] Show savings summary clearly

---

## Website Pages

### 🏠 Homepage

**Checklist:**
- [ ] Clearly communicate primary value proposition above the fold
- [ ] Design compelling hero section with:
  - [ ] Clear headline
  - [ ] Supporting text
  - [ ] High-quality imagery/video
  - [ ] Primary CTA
- [ ] Provide intuitive, accessible navigation
- [ ] Establish clear content hierarchy
- [ ] Include multiple calls-to-action throughout
- [ ] Show social proof (testimonials, reviews, logos)
- [ ] Display key features/benefits
- [ ] Ensure fast loading time
- [ ] Make fully responsive for all devices
- [ ] Include clear next steps for visitors
- [ ] Add search functionality if applicable
- [ ] Optimize for SEO (title, meta description, headers)
- [ ] Include footer with essential links

### 🔐 Login Page

**Checklist:**
- [ ] Keep design simple and focused
- [ ] Provide clear labels for email and password fields
- [ ] Include "Show password" toggle
- [ ] Display "Forgot password" link prominently
- [ ] Provide clear "Login" button
- [ ] Show loading state during authentication
- [ ] Display clear error messages for:
  - [ ] Incorrect credentials
  - [ ] Account locked
  - [ ] Network errors
- [ ] Offer "Remember me" option
- [ ] Provide social login options when appropriate
- [ ] Include link to sign up page
- [ ] Support keyboard navigation
- [ ] Implement rate limiting for security
- [ ] Redirect to appropriate page after login
- [ ] Support password managers
- [ ] Add CAPTCHA for suspicious activity
- [ ] Ensure HTTPS/SSL for security

### ✍️ Sign Up Page

**Checklist:**
- [ ] Keep form as short as possible
- [ ] Request only essential information
- [ ] Provide clear labels for all fields
- [ ] Include password strength indicator
- [ ] List password requirements clearly
- [ ] Require password confirmation
- [ ] Provide "Show password" toggle
- [ ] Validate email format
- [ ] Check email availability in real-time
- [ ] Display terms of service and privacy policy links
- [ ] Require explicit consent to terms
- [ ] Offer social sign-up options
- [ ] Show clear error messages
- [ ] Display loading state during registration
- [ ] Send verification email after sign-up
- [ ] Redirect to onboarding or main app after sign-up
- [ ] Include link to login page for existing users
- [ ] Ensure HTTPS/SSL security

### 💰 Pricing Page

**Checklist:**
- [ ] Display all pricing tiers clearly
- [ ] Highlight recommended/popular plan
- [ ] List features for each tier with clear comparison
- [ ] Show pricing frequency options (monthly/annual)
- [ ] Display annual savings when applicable
- [ ] Provide currency selector for international users
- [ ] Include clear, prominent CTA buttons
- [ ] Explain any limits or restrictions
- [ ] Offer free trial if available
- [ ] Display money-back guarantee if applicable
- [ ] Show pricing transparently (no hidden fees)
- [ ] Include FAQ section for common questions
- [ ] Provide contact option for custom/enterprise plans
- [ ] Use consistent terminology across tiers
- [ ] Ensure mobile-friendly comparison table
- [ ] Add social proof (testimonials, customer logos)
- [ ] Include upgrade/downgrade information

### 🛒 Cart Page

**Checklist:**
- [ ] Display all cart items clearly with:
  - [ ] Product image
  - [ ] Product name
  - [ ] Price
  - [ ] Quantity selector
  - [ ] Subtotal
  - [ ] Remove option
- [ ] Allow quantity adjustment
- [ ] Update totals automatically on changes
- [ ] Show running subtotal
- [ ] Display shipping costs (or "calculated at checkout")
- [ ] Show taxes if applicable
- [ ] Display estimated total
- [ ] Provide promo code field
- [ ] Show applied discounts clearly
- [ ] Offer "Save for later" option
- [ ] Show "Continue shopping" link
- [ ] Provide clear "Proceed to checkout" button
- [ ] Handle out-of-stock items
- [ ] Show stock availability
- [ ] Display recently viewed items
- [ ] Save cart across sessions
- [ ] Show shipping estimates if applicable
- [ ] Provide product recommendations

### 📞 Contact Us Page

**Checklist:**
- [ ] Provide multiple contact methods
- [ ] Include clear contact form with:
  - [ ] Name field
  - [ ] Email field
  - [ ] Subject/reason dropdown
  - [ ] Message textarea
  - [ ] Attachment option
- [ ] Display email address directly
- [ ] Show phone number with hours
- [ ] Include physical address if applicable
- [ ] Embed map for office location
- [ ] Display expected response time
- [ ] Show support hours clearly
- [ ] Provide social media links
- [ ] Link to FAQ/Help Center
- [ ] Send confirmation email after submission
- [ ] Show clear success message
- [ ] Ensure form validation works properly
- [ ] Make page accessible
- [ ] Include relevant team members if applicable

### 📝 Blog Page

**Checklist:**
- [ ] Display posts in scannable format
- [ ] Show post preview with:
  - [ ] Featured image
  - [ ] Title
  - [ ] Excerpt/summary
  - [ ] Author
  - [ ] Date
  - [ ] Category/tags
  - [ ] Read time
- [ ] Provide clear post hierarchy
- [ ] Include search functionality
- [ ] Offer filtering by category/tag
- [ ] Implement pagination or infinite scroll
- [ ] Show featured/popular posts
- [ ] Include subscribe option
- [ ] Make posts shareable on social media
- [ ] Ensure responsive design
- [ ] Optimize images for performance
- [ ] Implement proper SEO
- [ ] Show related posts
- [ ] Include author bio
- [ ] Allow comments if appropriate

### 🎯 404 Error Page

**Checklist:**
- [ ] Clearly state the page wasn't found
- [ ] Use friendly, helpful language (not technical jargon)
- [ ] Maintain site branding and navigation
- [ ] Provide search functionality
- [ ] Link to homepage
- [ ] Suggest popular pages
- [ ] Include sitemap or main navigation
- [ ] Add helpful suggestions ("Check the URL", "Try searching")
- [ ] Consider adding humor (brand-appropriate)
- [ ] Log 404 errors for fixing broken links
- [ ] Ensure proper 404 status code is returned
- [ ] Make design consistent with main site
- [ ] Keep design simple and uncluttered

### 👥 Team Page

**Checklist:**
- [ ] Display team members with:
  - [ ] Professional photo
  - [ ] Name
  - [ ] Role/title
  - [ ] Short bio
  - [ ] Social links (LinkedIn, Twitter, etc.)
- [ ] Maintain consistent photo style
- [ ] Use appropriate layout (grid or list)
- [ ] Show team hierarchy if relevant
- [ ] Include contact information when appropriate
- [ ] Ensure photos are high-quality and consistent size
- [ ] Make page responsive
- [ ] Consider adding fun facts or personal touches
- [ ] Link to individual profiles if available
- [ ] Show company values or culture
- [ ] Include "Join us" CTA for careers

### 💼 Careers Page

**Checklist:**
- [ ] Clearly display company mission and values
- [ ] Show benefits and perks
- [ ] List open positions with:
  - [ ] Job title
  - [ ] Location/remote options
  - [ ] Department
  - [ ] Job type (full-time, part-time, contract)
  - [ ] Brief description
- [ ] Provide filtering options (location, department, type)
- [ ] Include search functionality
- [ ] Show company culture (photos, videos)
- [ ] Display employee testimonials
- [ ] Explain application process
- [ ] Provide clear "Apply" buttons
- [ ] Include contact for questions
- [ ] Show diversity and inclusion commitment
- [ ] Display office locations
- [ ] Highlight career growth opportunities
- [ ] Include benefits information
- [ ] Make application process straightforward

---

## Brand Elements

### 🎨 Logo

**Checklist:**
- [ ] Design logo that is:
  - [ ] Simple and memorable
  - [ ] Scalable (works at all sizes)
  - [ ] Versatile (works in different contexts)
  - [ ] Timeless (won't look dated quickly)
  - [ ] Appropriate for target audience
- [ ] Create multiple variations:
  - [ ] Full color primary version
  - [ ] Single color version
  - [ ] Black version
  - [ ] White/reverse version
  - [ ] Icon-only version
  - [ ] Horizontal and vertical layouts
- [ ] Ensure legibility at small sizes
- [ ] Maintain clear space around logo (minimum padding)
- [ ] Provide usage guidelines:
  - [ ] Minimum size specifications
  - [ ] Color specifications (RGB, CMYK, HEX)
  - [ ] Don'ts (stretching, rotating, effects, etc.)
  - [ ] Background usage rules
- [ ] Supply in multiple formats:
  - [ ] SVG (for web scalability)
  - [ ] PNG (with transparent background)
  - [ ] JPEG (when needed)
  - [ ] AI/EPS (for print)
- [ ] Document logo placement rules
- [ ] Test on various backgrounds
- [ ] Ensure consistency across all touchpoints

### ✍️ Typography

**Checklist:**
- [ ] Select fonts that:
  - [ ] Reflect brand personality
  - [ ] Are highly legible
  - [ ] Work across all mediums
  - [ ] Pair well together (2-3 fonts maximum)
- [ ] Define typographic hierarchy:
  - [ ] H1 - Main headlines
  - [ ] H2 - Section headers
  - [ ] H3-H6 - Subheadings
  - [ ] Body text
  - [ ] Caption/small text
  - [ ] Button text
- [ ] Specify for each level:
  - [ ] Font family
  - [ ] Font weight
  - [ ] Font size (desktop and mobile)
  - [ ] Line height
  - [ ] Letter spacing
  - [ ] Text color
- [ ] Ensure web-safe fonts or proper web font loading
- [ ] Provide font fallback stack
- [ ] Test readability on various devices
- [ ] Ensure sufficient contrast (WCAG AA: 4.5:1)
- [ ] Define text alignment rules
- [ ] Specify maximum line length for readability (50-75 characters)
- [ ] Document font licensing
- [ ] Optimize web font loading for performance

### 🎭 Tone of Voice

**Checklist:**
- [ ] Define brand personality with adjectives (e.g., friendly, professional, playful)
- [ ] Establish voice characteristics:
  - [ ] Formal vs. casual
  - [ ] Serious vs. humorous
  - [ ] Technical vs. simple
  - [ ] Respectful vs. irreverent
- [ ] Create guidelines for:
  - [ ] Word choice (use/avoid lists)
  - [ ] Sentence structure
  - [ ] Punctuation style
  - [ ] Emoji usage
  - [ ] Capitalization conventions
- [ ] Provide examples of good vs. bad copy
- [ ] Address different contexts:
  - [ ] Marketing materials
  - [ ] Product interface
  - [ ] Customer support
  - [ ] Error messages
  - [ ] Social media
  - [ ] Email communications
- [ ] Define how to address users (you, we, first person, etc.)
- [ ] Establish inclusive language guidelines
- [ ] Create a word/phrase dictionary
- [ ] Document brand stories and messaging pillars
- [ ] Ensure consistency across all channels

### 🎨 Color Palette

**Checklist:**
- [ ] Define primary brand color
- [ ] Select 2-3 secondary colors
- [ ] Create neutral palette (grays, black, white)
- [ ] Define accent colors
- [ ] Establish semantic colors:
  - [ ] Success (typically green)
  - [ ] Error (typically red)
  - [ ] Warning (typically yellow/orange)
  - [ ] Info (typically blue)
- [ ] Provide color specifications:
  - [ ] HEX values
  - [ ] RGB values
  - [ ] CMYK values (for print)
  - [ ] Pantone values (if applicable)
- [ ] Test color combinations for accessibility
- [ ] Ensure WCAG AA compliance (4.5:1 contrast ratio)
- [ ] Document color usage guidelines:
  - [ ] When to use each color
  - [ ] Background vs. foreground usage
  - [ ] Color ratios (60-30-10 rule)
- [ ] Consider color psychology and meaning
- [ ] Test colors across devices
- [ ] Account for colorblindness accessibility
- [ ] Create tints and shades for each color
- [ ] Document color don'ts

### 📷 Photography

**Checklist:**
- [ ] Define photography style:
  - [ ] Bright vs. moody
  - [ ] Candid vs. posed
  - [ ] Studio vs. natural setting
  - [ ] Color palette
  - [ ] Composition style
- [ ] Establish quality standards:
  - [ ] Minimum resolution
  - [ ] Aspect ratios
  - [ ] File formats
- [ ] Provide subject matter guidelines:
  - [ ] People (diversity, clothing, expressions)
  - [ ] Products (angles, lighting, context)
  - [ ] Environments
- [ ] Define editing style:
  - [ ] Filters and presets
  - [ ] Saturation levels
  - [ ] Contrast and brightness
- [ ] Document usage rights and attribution
- [ ] Create photo library organization system
- [ ] Specify image optimization requirements
- [ ] Provide examples of approved images
- [ ] Ensure diversity and inclusion in imagery

### 🎨 Iconography

**Checklist:**
- [ ] Define icon style:
  - [ ] Filled vs. outlined
  - [ ] Rounded vs. sharp corners
  - [ ] Simple vs. detailed
  - [ ] Consistent line weight
- [ ] Establish icon sizes:
  - [ ] 16px (UI elements)
  - [ ] 24px (standard)
  - [ ] 32px (larger actions)
  - [ ] 48px+ (feature illustrations)
- [ ] Create consistent icon set
- [ ] Ensure icons are:
  - [ ] Simple and recognizable
  - [ ] Culturally appropriate
  - [ ] Scalable
  - [ ] Consistent in style
- [ ] Provide usage guidelines:
  - [ ] When to use icons vs. text
  - [ ] Icon + label combinations
  - [ ] Color usage
  - [ ] Spacing rules
- [ ] Supply icons in multiple formats (SVG, PNG)
- [ ] Document icon meanings
- [ ] Create icon library/repository
- [ ] Ensure accessibility (proper labeling)
- [ ] Test icon recognition with users

---

## Topics

### 📱 Responsiveness

**Checklist:**
- [ ] Design for mobile-first approach
- [ ] Define breakpoints:
  - [ ] Mobile (320px - 767px)
  - [ ] Tablet (768px - 1024px)
  - [ ] Desktop (1025px+)
  - [ ] Large desktop (1440px+)
- [ ] Ensure content adapts to screen size
- [ ] Test on actual devices:
  - [ ] iOS (iPhone, iPad)
  - [ ] Android (various screen sizes)
  - [ ] Tablets
  - [ ] Desktop browsers
- [ ] Optimize touch targets for mobile (minimum 44x44px)
- [ ] Ensure text remains readable without zooming
- [ ] Adapt navigation for mobile (hamburger menu, etc.)
- [ ] Optimize images for different screen densities
- [ ] Test in both portrait and landscape orientations
- [ ] Ensure forms are usable on mobile
- [ ] Make tables responsive (scrollable or card view)
- [ ] Test with slow network connections
- [ ] Ensure videos are responsive
- [ ] Check font sizes scale appropriately
- [ ] Test with browser dev tools device emulation
- [ ] Verify no horizontal scrolling occurs

### 🌓 Dark Mode

**Checklist:**
- [ ] Create complete dark color palette
- [ ] Ensure sufficient contrast in dark mode (WCAG AA)
- [ ] Don't just invert colors (design specifically for dark)
- [ ] Use elevated surfaces for hierarchy
- [ ] Reduce pure white to avoid eye strain
- [ ] Test all UI states in dark mode:
  - [ ] Buttons (all states)
  - [ ] Forms
  - [ ] Modals
  - [ ] Notifications
- [ ] Adjust shadows and elevation for dark backgrounds
- [ ] Ensure images work in dark mode (consider overlays)
- [ ] Test syntax highlighting for code
- [ ] Provide easy toggle between light/dark modes
- [ ] Remember user preference
- [ ] Consider system preference (prefers-color-scheme)
- [ ] Transition smoothly between modes
- [ ] Test all pages in dark mode
- [ ] Ensure icons are visible in dark mode
- [ ] Check third-party components in dark mode
- [ ] Update brand colors for dark mode appropriately

### ✍️ UX Copy

**Checklist:**
- [ ] Use clear, concise language
- [ ] Write in active voice
- [ ] Keep sentences short and simple
- [ ] Avoid jargon and technical terms
- [ ] Be specific and actionable
- [ ] Use consistent terminology throughout
- [ ] Write for scanability (bullet points, short paragraphs)
- [ ] Provide helpful error messages that explain:
  - [ ] What went wrong
  - [ ] Why it happened
  - [ ] How to fix it
- [ ] Use positive language
- [ ] Address the user directly ("you", "your")
- [ ] Provide context for actions
- [ ] Write descriptive button labels (not just "Submit")
- [ ] Keep microcopy helpful and friendly
- [ ] Use progressive disclosure (show more as needed)
- [ ] Test copy with real users
- [ ] Ensure copy is inclusive and accessible
- [ ] Localize properly for different languages
- [ ] Maintain consistent brand voice
- [ ] Provide helpful placeholder text
- [ ] Write clear form labels and hints

---

## Quick Reference

### Essential Questions to Ask

**Before Starting Any Design:**
1. Who is the target audience?
2. What problem does this solve?
3. What is the primary user goal?
4. What devices will this be used on?
5. What are the accessibility requirements?
6. What are the technical constraints?
7. What is the timeline?

### Design Principles Priority

1. **Accessibility** - Usable by everyone
2. **Clarity** - Easy to understand
3. **Consistency** - Predictable patterns
4. **Feedback** - Users know what's happening
5. **Efficiency** - Quick to use
6. **Forgiveness** - Easy to undo mistakes
7. **Delight** - Pleasant to use

### Common Accessibility Requirements

- [ ] WCAG 2.1 Level AA compliance
- [ ] Minimum 4.5:1 contrast ratio for text
- [ ] All interactive elements keyboard accessible
- [ ] Proper heading hierarchy (H1→H2→H3)
- [ ] Alt text for all images
- [ ] Form labels properly associated
- [ ] Focus indicators visible
- [ ] Color not the only indicator
- [ ] Text can be resized to 200%
- [ ] Content linearizes properly

### Performance Checklist

- [ ] Images optimized and compressed
- [ ] Lazy loading for below-fold content
- [ ] Fonts optimized (subset, preload)
- [ ] CSS and JavaScript minified
- [ ] Critical CSS inlined
- [ ] Appropriate caching headers
- [ ] CDN usage for static assets
- [ ] Database queries optimized
- [ ] Third-party scripts loaded async
- [ ] Core Web Vitals targets met:
  - [ ] LCP < 2.5s
  - [ ] FID < 100ms
  - [ ] CLS < 0.1

### Testing Checklist

**Browser Testing:**
- [ ] Chrome (latest 2 versions)
- [ ] Firefox (latest 2 versions)
- [ ] Safari (latest 2 versions)
- [ ] Edge (latest version)
- [ ] Mobile browsers (iOS Safari, Chrome mobile)

**Device Testing:**
- [ ] iPhone (various models)
- [ ] Android phones (various sizes)
- [ ] iPad
- [ ] Android tablets
- [ ] Desktop (various resolutions)

**Functionality Testing:**
- [ ] All forms work correctly
- [ ] All links navigate properly
- [ ] Search functions correctly
- [ ] Authentication works
- [ ] Error states display properly
- [ ] Loading states show correctly
- [ ] Success messages appear
- [ ] Navigation works on all pages

**Accessibility Testing:**
- [ ] Keyboard navigation works
- [ ] Screen reader compatible
- [ ] Color contrast sufficient
- [ ] Focus indicators visible
- [ ] Alt text provided
- [ ] ARIA labels correct

### Useful Tools & Resources

**Design Tools:**
- Figma, Sketch, Adobe XD
- InVision, Zeplin (handoff)
- Principle, Framer (prototyping)

**Accessibility Tools:**
- WAVE (Web Accessibility Evaluation Tool)
- axe DevTools
- Lighthouse (Chrome DevTools)
- Color Contrast Analyzer

**Performance Tools:**
- Google PageSpeed Insights
- WebPageTest
- Lighthouse

**Testing Tools:**
- BrowserStack (cross-browser testing)
- Chrome DevTools (debugging)
- Responsively App (responsive testing)

---

## How to Use This Checklist

### 1. **At Project Start**
- Review relevant page and flow checklists
- Identify which components you'll need
- Plan for responsive design and accessibility from the beginning

### 2. **During Design**
- Reference component checklists as you design each element
- Ensure brand consistency with brand element checklists
- Consider all states (hover, active, disabled, error, etc.)

### 3. **Before Development Handoff**
- Verify all components meet checklist criteria
- Document any deviations or special cases
- Ensure design specs are complete

### 4. **During Development**
- Reference checklists during implementation
- Test each component against its checklist
- Verify accessibility requirements

### 5. **Before Launch**
- Complete full testing checklist
- Verify all user flows work end-to-end
- Run accessibility audit
- Test performance

### 6. **Post-Launch**
- Continue referencing for new features
- Update checklists based on learnings
- Maintain design system consistency
