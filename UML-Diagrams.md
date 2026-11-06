# UML Diagrams

This page documents the object-oriented design and application structure of our app, our campsite lottery and reservation management application.

The diagrams represent the current implementation of the project and will be updated as the application evolves.

---

## 1. Core Domain UML Class Diagram

The following UML class diagram illustrates the primary classes and interfaces used in Atomic-Cryptids, including their key attributes, methods, and relationships.

The diagram focuses on:

- **User:** The interface implemented by the application's three user roles.
- **Camper:** Searches for campsites, participates in lotteries and waiting lists, and manages reservations.
- **CampsiteOwner:** Creates and manages campsites and lotteries.
- **Admin:** Provides functionality for browsing users and campsites.
- **Campsite:** Represents a campsite and its associated details, capacity, and availability.
- **Reservation:** Represents a campsite reservation, including its dates and status.

### Class Diagram
<img width="1312" height="933" alt="atomic_cryptids_uml-Core domain UML drawio" src="https://github.com/user-attachments/assets/e4878c28-24cd-4a0d-a507-e18e43b288ca" />



---

## 2. Application Structure Diagram

The following diagram illustrates the organization of the application's main UI components and supporting functionality.

### Application Structure


<img width="1362" height="821" alt="atomic_cryptids_uml-Application architecture drawio" src="https://github.com/user-attachments/assets/edd846b5-2b69-4a12-869f-1730e626454a" />



---
