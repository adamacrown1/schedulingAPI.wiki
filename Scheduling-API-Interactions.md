# Background
The following document provides a developer an overview of how to interact with the Ignite FHIR APIs, and specifically Scheduling (GET /Slot, POST /Appointment, and GET /Appointment). 

# Prerequisites
* It is assumed access to the API has already been ascertained. 
* Developer has downloaded Postman.

# Overview
For our use case, we have interest as an external application developer to:
1. Identify open schedule slots for a specific provider, and slot type
2. Book an appointment on behalf of a consumer
3. Review that we've successfully booked the appointment

# Test Environment Variables
In our test environment, we will use the following variables to interact with the API:

* **Patient Name**:
`Wilma Smart`
* **Patient ID**:
`4342008`
* **Slot Type**:
`General Medicine`
* **Slot Type Coding**:
`http://snomed.info/sct`
* **Slot Type Code**:
`394581000`
* **Practitioner Name**:
`Carter, Kristen Cerner`
* **Practitioner ID**:
`605926`

# Identifying an Open Schedule
