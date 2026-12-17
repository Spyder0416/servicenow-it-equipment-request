# IT Equipment Request Manager
### ServiceNow Scoped Application | Application Development Portfolio

A custom ServiceNow application designed to streamline employee IT equipment requests, provide structured fulfillment tracking, and demonstrate secure application development on the ServiceNow platform.

**Platform:** ServiceNow Personal Developer Instance (PDI)  
**Application:** IT Equipment Request Manager  
**Scope:** `x_2339384_it_equ_0`  
**Primary Table:** `x_2339384_it_equ_0_eq_request`  
**Developer:** [Spyder0416](https://github.com/Spyder0416)

---

## Project Overview

## Application Source Code

**[Browse the ServiceNow Application Files](https://github.com/Spyder0416/servicenow-it-equipment-request/tree/sn_instances/dev506979)**

The `main` branch contains portfolio documentation, while the `sn_instances/dev506979` branch contains the ServiceNow-generated application files.

### Source Code and Configuration

- [Application Configuration](https://github.com/Spyder0416/servicenow-it-equipment-request/tree/sn_instances/dev506979/8035bcd78385df103418c750ceaad38d)
- [Table and Dictionary Definitions](https://github.com/Spyder0416/servicenow-it-equipment-request/tree/sn_instances/dev506979/8035bcd78385df103418c750ceaad38d/dictionary)
- [Application Modules, Roles, ACLs and Forms](https://github.com/Spyder0416/servicenow-it-equipment-request/tree/sn_instances/dev506979/8035bcd78385df103418c750ceaad38d/update)

Application files are maintained through ServiceNow Studio's Git source control integration to preserve configuration integrity and version history.

---



The IT Equipment Request Manager is a scoped ServiceNow application that provides a centralized system for employees to request workplace technology and for IT teams to manage those requests.

The project simulates a common enterprise IT service management scenario: replacing informal equipment requests made through email or messaging with a structured, trackable process.

The application is being developed as a hands-on portfolio project to demonstrate ServiceNow application development, data modeling, security configuration, and workflow automation.

## Business Problem

Organizations frequently receive requests for laptops, monitors, peripherals, and other workplace technology.

Without a centralized request management system, IT departments can experience:

- Inconsistent request documentation.
- Limited visibility into request status.
- Difficulty prioritizing equipment fulfillment.
- Unclear ownership and accountability.
- Inefficient approval and fulfillment processes.

**Proposed solution:** A centralized ServiceNow application that captures employee requests, maintains request records, and provides a foundation for role-based processing and automated approvals.

## Application Features

### Equipment Request Management

The application includes a custom Equipment Request table that supports the following equipment categories:

| Equipment | Stored Value |
|---|---|
| Laptop | `laptop` |
| Monitor | `monitor` |
| Keyboard | `keyboard` |
| Mouse | `mouse` |
| Docking Station | `dock` |
| Headset | `headset` |

Each request can capture the requested equipment, quantity, requesting employee, business justification, assignment, and fulfillment notes.

### Request Lifecycle

The application defines five request statuses:

1. **Requested** — The request has been submitted.
2. **Pending Approval** — The request is awaiting authorization.
3. **Approved** — The request has received approval.
4. **Rejected** — The request has been declined.
5. **Fulfilled** — IT has completed the equipment request.

These statuses establish the foundation for future automated approval and fulfillment workflows.

> The presence of lifecycle states does not necessarily indicate that automated transitions or approvals have been implemented.

## Data Model

### Equipment Request Table

**Table:** `x_2339384_it_equ_0_eq_request`

| Field | Data Type | Description |
|---|---|---|
| Requested for | Reference (`sys_user`) | Employee receiving the equipment |
| Equipment type | Choice | Requested hardware category |
| Quantity | Integer | Number of requested items |
| Justification | Multi-line text | Business reason for the request |
| Status | Choice | Current request lifecycle stage |
| Requested date | Date/Time | Date associated with the request |
| Assigned to | Reference (`sys_user`) | IT employee responsible for fulfillment |
| Notes | Multi-line text | Additional fulfillment information |

The table uses references to ServiceNow's existing User table, demonstrating how custom applications can integrate with platform data.

## Role-Based Access Control

The application's security model is designed around two primary roles.

| Role | Responsibility |
|---|---|
| Requester | Submit equipment requests and access authorized request records |
| Fulfiller | Review, manage, and fulfill equipment requests |

### Intended Access Model

| Permission | Requester | Fulfiller |
|---|---|---|
| Create requests | Yes | Yes |
| Read requests | Own requests | All authorized requests |
| Update requests | Restricted | Yes |
| Delete requests | No | No |
| Manage fulfillment | No | Yes |

The intended security architecture uses ServiceNow Access Control Lists (ACLs) to enforce least-privilege access.

ACL configuration and effective permissions should be validated using test users, impersonation, and direct record-access testing.

## Technical Architecture

**Platform:** ServiceNow  
**Application type:** Scoped application  
**Data storage:** Custom ServiceNow table  
**User references:** `sys_user`  
**Source control:** GitHub integration through ServiceNow Studio

### ServiceNow Technologies

| Technology | Application |
|---|---|
| Scoped Applications | Isolated application development |
| Tables and Dictionary Entries | Custom data modeling |
| Forms and Lists | Request entry and record management |
| Choice Fields | Equipment and status classification |
| Reference Fields | Integration with user records |
| Roles and ACLs | Role-based access control |
| Git Source Control | Application versioning and change tracking |

### Planned Development Extensions

The following enhancements are part of the project's development roadmap and should not be considered complete until implemented and tested:

- Client Scripts for form validation and user experience.
- Business Rules for server-side validation.
- Flow Designer workflows for manager approval.
- Automated notifications for request status changes.
- Inventory availability and stock tracking.
- Reporting and dashboards.
- Automated Test Framework (ATF) test cases.
- Scripted REST API integration.

## Example Use Case

**Scenario:** An employee needs a replacement laptop.

1. The employee opens the IT Equipment Request Manager.
2. They select Laptop as the equipment type.
3. They enter a quantity of one.
4. They provide a business justification.
5. The request is saved with the Requested status.
6. An authorized IT employee reviews the request.
7. Once approved and fulfilled, the request status is updated accordingly.

This example represents the intended end-to-end business process. Approval automation will be added as the project develops.

## Development Roadmap

- [x] Create a scoped ServiceNow application.
- [x] Define the Equipment Request table.
- [x] Configure equipment type choices.
- [x] Configure request lifecycle statuses.
- [x] Establish GitHub source control.
- [ ] Validate Requester and Fulfiller ACLs.
- [ ] Complete client-side and server-side validation.
- [ ] Implement manager approval automation.
- [ ] Add fulfillment notifications.
- [ ] Introduce an inventory tracking table.
- [ ] Create reporting dashboards.
- [ ] Implement automated tests.
- [ ] Document end-to-end test results.

Completed items reflect the application metadata verified in source control. Other items should be marked complete as implementation and testing are confirmed.

## Testing Strategy

The application will be evaluated using representative employee and IT fulfillment scenarios.

Planned test cases include:

| Test | Expected Result |
|---|---|
| Submit a valid equipment request | Request is saved |
| Submit an invalid quantity | Submission is rejected after validation is implemented |
| Requester accesses another employee's request | Access is denied |
| Requester attempts to change fulfillment status | Unauthorized modification is denied |
| Fulfiller accesses an authorized request | Access is granted |
| Approved request is fulfilled | Request status is updated appropriately |

Security testing will include verifying ACL behavior rather than relying solely on read-only form controls.

## Repository Structure

This repository is linked to ServiceNow's built-in Git source control integration.

ServiceNow exports application metadata, including supported configuration records and application files, in its generated repository structure.

**Important:** ServiceNow-generated metadata and checksum files should not be manually modified without understanding the implications for importing the application back into a ServiceNow instance.

## Screenshots

Application screenshots will be added as development progresses, including:

- Equipment Request form.
- Equipment Request list.
- Application navigation.
- Role and ACL configurations.
- Approval workflow.
- Request fulfillment process.

## Skills Demonstrated

This project is intended to demonstrate practical experience with:

- ServiceNow scoped application development.
- Relational data modeling and reference fields.
- Application navigation and form configuration.
- Role-based access control.
- JavaScript-based application logic.
- Workflow design and process automation.
- GitHub source control and technical documentation.
- IT service management business processes.

## Future Enhancements

A future version could expand the application into a more complete IT asset request and inventory management solution.

Potential improvements include tracking available inventory quantities, linking fulfilled requests to specific hardware assets, automatically updating stock levels, and providing dashboards for equipment demand and fulfillment performance.

## Disclaimer

This is an independent educational and professional portfolio project developed using a ServiceNow Personal Developer Instance.

It is not an official ServiceNow product or a production deployment.

---

**Developed by [Spyder0416](https://github.com/Spyder0416)**  
*ServiceNow Application Development | IT Service Management | Business Process Automation*
