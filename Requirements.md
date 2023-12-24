The document outlines the requirements for a laboratory exercise aimed at developing a collaborative system for a volunteer coordination
platform during natural disasters. This system is intended to facilitate the logging of assistance requests (e.g., for essential goods) and
addressing the needs in a community affected by a natural disaster. The platform will enable citizens to declare specific needs or surplus
goods for donation. Here's a detailed analysis of the requirements:

1. **System Overview:**
    - A collaborative system for registering requests for aid and serving community needs during natural disasters.
    - Citizens can declare their specific needs or surplus items for donation.

2. **User Types:**
    - **Administrator (Base)**: Manages the system, including user accounts, storage, and announcements.
    - **Rescuer**: Views requests/offers, manages vehicle load, and handles tasks.
    - **Citizen**: Creates an account, logs requests for items, and responds to announcements for item needs.

3. **Functional Specifications:**
    - **Administrator Functions**:
        - Login/Logout mechanism.
        - Managing base storage: Adding/editing items and categories, loading item descriptions and categories from a JSON file.
        - Viewing a map with various markers for vehicles, requests, and offers.
        - Applying filters on map views.
        - Viewing the status of the storage.
        - Viewing service statistics.
        - Creating rescuer accounts.
        - Creating announcements for needed items.

    - **Rescuer Functions**:
        - Similar Login/Logout mechanism.
        - Managing vehicle load with no load limit.
        - Viewing map with markers for their location, base, requests, and offers.
        - Handling current tasks displayed in a separate panel.

    - **Citizen Functions**:
        - Account creation with personal details and location.
        - Similar Login/Logout mechanism.
        - Managing requests: Creating new requests for items, viewing current and past requests.
        - Managing announcements and offers: Responding to announcements, viewing current and past offers.

4. **Initial Setup:**
    - Shared repository for product categories and products.
    - Items for distribution loaded from a JSON file or the shared repository.
    - At least 3 rescuer vehicles and 5 citizen accounts with predefined locations.
    - The base's initial location is flexible, preferably in a city center.

5. **Technology and Implementation Constraints:**
    - Teams of up to three members.
    - Core deliverables must be implemented using technologies taught in the course (PHP, JavaScript, Node.js, HTML).
    - The application's appearance and functionality will be evaluated.
    - Use open-source technologies for the database, maps, and charts.
    - AJAX techniques for data loading.
    - Proper database indexing to speed up queries.

6. **Deliverables:**
    - A concise report including database design, application presentation, server settings, and source code.
    - An export of the database.
    - All items submitted in a compressed file.

This document presents a comprehensive outline for developing a web-based application that facilitates disaster response coordination. The
requirements focus on three primary user roles (Administrator, Rescuer, Citizen) with specific functionalities and interactive map features.
The project emphasizes the use of AJAX, open-source technologies, and efficient database management.