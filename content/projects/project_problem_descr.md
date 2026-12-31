Title: Project Problem Description
date: 2026-12-27
tags: projects, teams, grading
authors: Abram Hindle, Michelle Deng, Raj Prasad
status: published
summary: Project Problem Description
[TOC]

# Project Problem Description

Warning: This is subject to change!

## **Hotel Reservation System Application**

You are to design and implement a simple, attractive, and easy-to-use Android application to satisfy the following goals. Your design must be flexible enough to allow developers to extend or migrate it.

## **Description:**

Hotels often rely on third-party booking platforms to manage reservations. This can be convenient, but it can also be expensive. What if a hotel owner wants their own app instead? Maybe they want to avoid extra platform fees. Maybe they want more control. Maybe they just want guests to book directly with them. 

We want a mobile application where people can search for hotels and reserve rooms directly. Some hotel rooms are especially popular, such as exclusive suites. Hotels can also be very busy during festivals, conferences, and holidays. We want to give guests a fair chance to reserve a room without having to sit refreshing a webpage.

How? Lottery! If I work at a hotel, I can offer an exclusive suite through a lottery or put several rooms in a lottery for a busy weekend. I can let guests join the waiting list for a week. After the week is up, the system will randomly select guests and notify them. The selected guests have a limited time to confirm their reservations. If they decide they do not want the room, they can always decline. I can monitor the progress and view the final list of guests who reserved rooms. Rooms offered through a lottery cannot be reserved directly for those dates while the lottery and its booking period are active.

The application should also help hotel staff run the hotel day to day. Hotel staff can manage hotel information, room listings, reservations, and room lotteries. They can also check guests in and out, assign rooms, update room status, and send notifications. Admins can manage user accounts, review logs, and remove content that violates app policy.

## **Features:**

1. Room Reservation System:

    + Guests can reserve available hotel rooms directly through the app.
    + Guests can view current and past reservations.
    + Guests can cancel a reservation.

2. Availability Schedule:

    + Guests can search for available rooms based on location, dates, number of rooms, and number of guests.
    + Hotel staff can view room availability for a date or range of dates.

3. Room Lottery System:

    + Hotel staff can offer rooms through a lottery for special rooms or high demand dates.
    + Guests can join and leave lotteries.
    + The system can randomly select lottery winners.

4. Real-Time Room Status Updates:

    + Hotel staff can view and update room status, such as occupied, dirty, clean, or out of service.

5. Guest Check-In and Check-Out:

    + Hotel staff can assign rooms to guests and manage check-in and check-out.

6. QR Code Scanning:

    + Guests can scan promotional QR codes to view hotel or room details and join an active lottery.

7. Firebase Integration:

    + Utilize Firebase for storing hotel details, guest profiles, reservations, lottery information, notifications, room status updates, ratings, and uploaded images.

8. Multi-User Interaction:

    + Distinguish between guests, hotel staff, and admins with different roles and privileges.

9. Image Upload:

    + Hotel staff can upload hotel and room images.
    + Guests can upload profile images.

10. Notifications:

    + Guests can receive notifications about reservations, cancellations, lottery results, and availability changes from staff.
    + Hotel staff can send notifications to guests.

11. Ratings:

    + Guests can leave ratings for hotels they stayed in.

**Scenario:**

1. I am travelling to Edmonton for a weekend conference in two weeks and I need a hotel room. I open the hotel reservation app and search for hotels by location and dates. I filter by number of guests and number of rooms. The app shows a list of hotels available for booking, including the starting price for each hotel. I find a hotel I like, but the rooms for that weekend are only available through a lottery. I view the hotel details and join the lottery. Two days later, I receive a notification that I won. I open the app, select an available room, and confirm my reservation before the booking deadline. I receive a confirmation and download a record of my reservation. Yippee!

2. I work at the front desk of a hotel. A guest calls about their reservation for today, so I open the app and search for their incoming reservation by last name. I check the guest information and pre-assign them to a clean available room. After the guest checks out, I update the room status to dirty so housekeeping knows the room needs to be cleaned. When housekeeping finishes, the room status is updated to clean and the room becomes available for another guest.

3. I manage a small hotel near Jasper and want guests to book directly with us instead of through a third-party booking website. Summer is coming up, so I open the app and update the hotel description, check-in time, check-out time, room prices, and room images. I add a few rooms coming back from 'out of service' status and make sure the available rooms are visible to guests searching for summer dates. Later, I check the incoming reservations and notice that one uploaded image is outdated, so I remove it and upload a newer one. Now guests can see the correct hotel information and reserve rooms directly through our app. 

**Actors:**

+ Guest: A person who searches for hotels, reserves rooms, manages reservations, and participates in the lottery system.

+ Hotel Staff: A person who manages hotel information, rooms, reservations, lotteries, guest profiles, room status, and guest notifications.

+ Admin: A person who manages user accounts, reviews logs, and removes content that violates app policy.

**Glossary:**

+ QR Code: A scannable code, either a barcode, a QR code, or other code scannable by QR code scanning libraries

+ Hotel: A listing that includes hotel name, location, description, available rooms, images, policies, check-in time, and check-out time

+ Room: A hotel room that can be reserved. It has a room type, description, price, capacity, status, optional image, and availability.

+ Reservation: A confirmed booking for one or more hotel rooms during a selected date range.

+ Waiting List: A list of guests who have entered a specific room lottery.

+ Lottery: A system that randomly selects guests from a waiting list for a chance to reserve a room.

+ Profile: A screen on the application that holds information about a guest

**User Stories:**

User needs are expressed in the form of partial user stories:

As a (role), I want (goal).

These descriptions may change to correct omissions and clarify noticed issues. New requirements will be introduced for the final project part.

**Guest:**

US 01.01.01 As a guest, I want to search for hotels by keyword.

US 01.01.02 As a guest, I want to filter rooms by location, dates, number of rooms, and number of people.

<!-- <mark style="background-color: lightblue">US 01.01.03 As a guest, I want to optionally filter rooms by price range.</mark> -->

US 01.01.04 As a guest, I want to see a list of hotels available for booking based on my filters.

US 01.01.05 As a guest, I want to see the starting price for each hotel in the list of available hotels.

US 01.01.06 As a guest, I want to see a map of hotels available for booking based on my filters.

US 01.02.01 As a guest, I want to select a hotel to see a list of rooms available at that hotel.

US 01.02.02 As a guest, I want to see hotel room details.

US 01.02.03 As a guest, I want to see room price, description, check-in time, and check-out time.

US 01.02.04 As a guest, I want to join an active lottery from the hotel details page.

US 01.03.01 As a guest, I want to view hotel details by scanning a promotional QR code.

US 01.04.01 As a guest, I want to reserve a room.

US 01.04.02 As a guest, I want to reserve a room from its details page.

US 01.04.03 As a guest, I want to cancel my reservation.

US 01.05.01 As a guest, I want to provide personal information when reserving a room.

US 01.06.01 As a guest, I want to receive a notification when I have successfully reserved a room.

US 01.07.01 As a guest, I want to download a record of my reservation.

US 01.08.01 As a guest, I want to view a list of all my current reservations.

US 01.08.02 As a guest, I want to view a list of all my past reservations.

US 01.09.01 As a guest, I want to join a room lottery.

US 01.09.02 As a guest, I want to leave a room lottery I joined.

US 01.09.03 As a guest, I want to receive a notification if I win the lottery.

US 01.09.04 As a guest, I want to receive a notification if I do not win the lottery.

US 01.09.05 As a guest, I want to reserve a room after winning the lottery.

US 01.09.06 As a guest, I want to decline my chance to reserve a room.

US 01.10.01 As a guest, I want to opt out of notifications.

US 01.11.01 As a guest, I want to edit my profile.

US 01.11.02 As a guest, I want to add a name, email, and phone number to my profile.

US 01.11.03 As a guest, I want to request to delete my profile.

<!-- <mark style="background-color: lightblue">US 01.11.04 As a guest, I want to add, update, or remove my profile image.</mark> -->

US 01.12.01 As a guest, I want to leave a rating of the hotel I stayed in.

<!-- <mark style="background-color: lightblue">US 01.12.02 As a guest, I want to post a review for a hotel.</mark> -->

**Hotel Staff:**

US 02.01.01 As hotel staff, I want to check in a guest.

US 02.01.02 As hotel staff, I want to check out a guest.

US 02.02.01 As hotel staff, I want to send notifications to guests.

US 02.03.01 As hotel staff, I want to view all guest profiles.

US 02.03.02 As hotel staff, I want to update guest profile information.

US 02.04.01 As hotel staff, I want to update room status.

US 02.04.02 As hotel staff, I want to set a room's status to clean, occupied, dirty, or out of service.

US 02.04.03 As hotel staff, I want to view all rooms.

US 02.04.04 As hotel staff, I want to see which rooms are ready for guests based on room status.

US 02.05.01 As hotel staff, I want to assign a room to a guest before they check in.

US 02.06.01 As hotel staff, I want to see reservations for guests arriving on a selected date.

US 02.06.02 As hotel staff, I want to see all reservations.

US 02.06.03 As hotel staff, I want to filter reservations by incoming, outgoing, cancelled, or past.

US 02.07.01 As hotel staff, I want to use my staff profile to act as a guest.

US 02.08.01 As hotel staff, I want to add hotel information.

US 02.08.02 As hotel staff, I want to update hotel information and images.

US 02.09.01 As hotel staff, I want to add hotel rooms.

US 02.09.02 As hotel staff, I want to update hotel room information and images.

US 02.09.03 As hotel staff, I want to remove hotel rooms.

US 02.10.01 As hotel staff, I want to create a room lottery for selected dates.

US 02.10.02 As hotel staff, I want to set when guests can enter the lottery.

US 02.10.03 As hotel staff, I want to set when lottery winners can reserve a room.

US 02.10.04 As hotel staff, I want to set how many guests can win the lottery.

US 02.10.05 As hotel staff, I want the system to automatically select winners after the entry period ends.

US 02.10.06 As hotel staff, I want to view the guests who entered the lottery.

US 02.10.07 As hotel staff, I want to view the lottery winners.

US 02.11.01 As hotel staff, I want the system to generate a unique QR code that links to the hotel or room details.

**Admin:**

US 03.01.01 As an admin, I want to remove registered hotels.

US 03.02.01 As an admin, I want to remove profiles.

US 03.03.01 As an admin, I want to remove images.

US 03.04.01 As an admin, I want to view all hotels.

US 03.05.01 As an admin, I want to view all profiles.

US 03.06.01 As an admin, I want to view uploaded images so I can remove them if necessary.

US 03.07.01 As an admin, I want to remove hotel staff who violate app policy.

US 03.08.01 As an admin, I want to review logs of all notifications.

<!-- <mark style="background-color: lightblue">US 03.09.01 As an admin, I want to remove hotel ratings that violate app policy.</mark>

<mark style="background-color: lightblue">US 03.10.01 As an admin, I want to remove hotel reviews that violate app policy.</mark> -->

US 03.11.01 As an admin, I want to use my admin profile to act as hotel staff or a guest.

**WOW Factor:**

1. Guest Loyalty System
    - Guests can earn points for completed stays.
    - Guests can view their loyalty rank, points, and perks.
    - Guests can see how many points they need to reach the next rank.
    - Guests can receive benefits such as discounts or room upgrades based on their loyalty rank.

2. Event / Group Booking System
    - Guests can request a block of rooms for events such as weddings, conferences, sports teams, or large group trips.
    - Hotel staff can approve, reject, or modify group booking requests.
    - Guests can view the status of their group booking request.

3. Advanced Messaging System
    - Guests and hotel staff can exchange messages about reservations, check-in questions, and room requests.
    - Hotel staff can exchange internal messages, such as front desk messages to maintenance.
    - Message logs can be reviewed by admins.

4. Advanced Review System
    - Guests can reply to hotel reviews.
    - Guests can react to hotel reviews.

5. Accessibility Mode
    - Guests can use colour blind mode.
    - Guests can adjust font, button, and UI component size.
    - Guests can use simplified layouts for easier navigation.

6. Housekeeping Workflow Dashboard
    - Hotel staff can view rooms grouped by cleaning status.
    - Hotel staff can assign cleaning tasks to housekeeping staff.
    - Room status can update in real time as rooms move from dirty to being cleaned to clean.

7. Advanced Analytics Dashboard
    - Hotel staff can view analytics such as occupancy rate, revenue, cancellation count, room status counts, and reservation trends.

