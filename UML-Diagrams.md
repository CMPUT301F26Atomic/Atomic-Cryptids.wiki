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

<img width="1000" height="900" alt="atomic_cryptids_uml_updated-Core domain UML" src="https://github.com/user-attachments/assets/378e2b86-50d0-4b0a-9e51-277d1b35d486" />



---

## 2. Application Structure Diagram

The following diagram illustrates the organization of the application's main UI components and supporting functionality.

### Application Structure



<img width="1800" height="1000" alt="application_structure(1)" src="https://github.com/user-attachments/assets/908a7535-d779-489f-8308-dbdf5a225443" />

---
