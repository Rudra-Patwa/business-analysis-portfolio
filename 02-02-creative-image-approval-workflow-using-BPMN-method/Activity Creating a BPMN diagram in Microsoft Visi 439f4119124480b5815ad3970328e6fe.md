# Activity: Creating a BPMN diagram in Microsoft Visio

![image.png](image.png)

# Creative Image Design & Approval Workflow

**Project Type:** Business Process Modeling

**Role:** Business Analyst

**Modeling Standard:** BPMN 2.0

**Tool:** Excalidraw

**Project Type:** Simulated Business Case Study

## 1. Business Background

A creative agency needs a standardized process for designing images and obtaining approval from both its Creative Director and the Client.

The process involves multiple participants, including the Director, Designer, and Client.

Without a clearly documented workflow, approval responsibilities and revision cycles can become confusing.

## 2. Business Problem

The agency needs a clear workflow to ensure that:

- The Director reviews the initial client brief.
- The Designer creates the requested image.
- The Director reviews the design before sending it to the Client.
- The Client can approve or reject the image.
- Rejected or adjustment-required images return to the Designer.
- Only client-approved images are finalized.

## 3. Project Objective

To model the image design and approval process using BPMN 2.0, clearly defining participant responsibilities, activities, decision points, and communication between the agency and Client.

## 4. Stakeholders

| Stakeholder | Responsibility |
| --- | --- |
| Director | Reviews brief, reviews image, approves design and finalizes image |
| Designer | Creates and revises images |
| Client | Reviews and approves or rejects images |

## 5. Proposed Process

1. Client brief is received.
2. Director reviews the brief.
3. Designer creates the image.
4. Director reviews the image.
5. If adjustments are required, the image returns to the Designer.
6. If approved, the image is sent to the Client.
7. Client reviews the image.
8. If rejected, the image returns to the Designer for redesign.
9. If approved, the Director finalizes the image.
10. The process ends with the final image.

## 6. BPMN Elements Used

- Pools: Creative Agency and Client.
- Lanes: Director, Designer, and Client.
- Tasks: Review Brief, Design Image, Review Image, and Finalize Image.
- Exclusive Gateways: Director Approval and Client Approval.
- Sequence Flows: Internal workflow connections within the Creative Agency Pool and Client Pool.
- Message Flows: Communication between the Creative Agency and Client Pools.
- Start Event: Client Brief Received.
- End Event: Final Image.

## 7. Expected Business Benefits

- Clear responsibilities for each participant.
- Standardized design and approval workflow.
- Better visibility of revision and rejection cycles.
- Improved communication between the agency and Client.
- Reduced confusion around approval responsibilities.

## 8. Deliverable

A BPMN 2.0 process diagram illustrating the image design, internal review, client approval, revision, and finalization workflow.