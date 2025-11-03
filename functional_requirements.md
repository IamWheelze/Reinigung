# Functional Requirements Document: Customer & Provider Portals

## 1. Overview

This document outlines the functional requirements for a new feature on the Shaddy Reinigung website: a comprehensive portal system with separate sign-in areas for **Customers** and **Service Providers**. This system will transform the website from a static brochure site into a dynamic platform for booking and managing cleaning services.

## 2. User Roles

The system will support three distinct user roles:

*   **Customer:** A user who books and manages cleaning services for their property.
*   **Service Provider:** A cleaner or cleaning team member who views and manages their assigned jobs.
*   **Administrator:** A back-office user (e.g., Shaddy) who manages the entire platform, including users, bookings, and services.

## 3. Core Features (All Users)

### 3.1. Authentication

*   **Registration:**
    *   Separate sign-up forms for Customers and Service Providers.
    *   Users must provide a valid email and create a password.
    *   Passwords must be securely hashed and stored.
*   **Login:**
    *   A single sign-in page for all user types.
    *   Users enter their email and password to gain access to their respective portals.
*   **Password Reset:**
    *   A "Forgot Password" feature that allows users to reset their password via an email link.
*   **Logout:**
    *   Users must be able to securely log out of their accounts.

## 4. Customer Portal Features

### 4.1. Dashboard
*   A personalized welcome screen.
*   An overview of upcoming scheduled cleanings.
*   A summary of recent activity or past bookings.

### 4.2. Booking Management
*   **Create New Booking:** An intuitive form to schedule a new cleaning service (similar to the current form, but integrated with their account).
*   **View Bookings:** A list of all upcoming and past bookings with details (date, service, price, assigned provider).
*   **Reschedule Booking:** Ability to request a new date/time for an upcoming service (subject to provider availability and business rules).
*   **Cancel Booking:** Ability to cancel an upcoming service (subject to cancellation policy).

### 4.3. Profile Management
*   Update personal information (name, phone number).
*   Manage saved addresses.

### 4.4. Billing & Payment
*   View payment history and download invoices for past services.
*   (Future Scope) Securely store a payment method.

## 5. Service Provider Portal Features

### 5.1. Dashboard
*   A personalized welcome screen.
*   An overview of upcoming assigned jobs for the day/week.
*   Alerts for new job offers.

### 5.2. Job Management
*   **View Job Calendar:** A calendar view of their schedule.
*   **View Job Details:** Access to full details for each assigned job (customer name, address, service details, special notes).
*   **Accept/Decline Jobs:** Ability to accept or decline new job assignments.
*   **Update Job Status:** Mark jobs as "In Progress" and "Completed".

### 5.3. Profile Management
*   Update personal contact information.
*   Manage their availability or work schedule.

### 5.4. Earnings
*   View a history of completed jobs and associated earnings.

## 6. Administrator Portal Features

### 6.1. User Management
*   View and manage all Customer and Service Provider accounts.
*   Manually approve new Service Provider accounts.
*   Deactivate or delete user accounts.

### 6.2. Booking Management
*   View all bookings across the entire system.
*   Manually assign Service Providers to new bookings.
*   Handle rescheduling and cancellation requests.

### 6.3. Service Management
*   Create, edit, and delete the types of cleaning services offered on the site.
*   Update the pricing logic and rules for the estimator.

## 7. Non-Functional Requirements

*   **Security:** The platform must be secure, protecting user data and payment information. All communication should be over HTTPS.
*   **Usability:** The portals should be intuitive, easy to navigate, and fully responsive (mobile-friendly).
*   **Performance:** The pages should load quickly, even with a large number of users or bookings.
