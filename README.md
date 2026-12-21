# RoomIQ — AI-Powered Property Listing Platform

An AI-powered real estate listing platform that analyzes and grades property photos (**A–D**) based on lighting, clarity, and presentation. It helps buyers quickly identify high-quality listings while encouraging sellers to upload better images through automated, real-time visual feedback.

## System Overview
| Feature | Role | Description |
| :--- | :--- | :--- |
| **Photo Grading Engine** | TensorFlow.js + Teachable Machine | Evaluates uploaded property images across lighting, clarity, and presentation |
| **Quality Scale** | Grading Logic | Assigns standardized `A`–`D` grades and confidence scores to each listing |
| **Seller Dashboard** | Upload Interface | Allows sellers to upload property photos and receive instant quality ratings |
| **Buyer Interface** | Ranked Feed | Sorts and filters property listings automatically by AI quality score |

---

## Architecture & Data Flow

```mermaid
flowchart LR
    S[Seller Dashboard] -->|Upload Property Photos| IMG[Image Input]
    IMG -->|Client-Side Inference| TM["Teachable Machine\n(TensorFlow.js Model)"]
    TM -->|Lighting · Clarity · Presentation| G{Grading Engine\nA–D}
    G -->|Score + Metadata| DB[(Listings Store)]
    DB -->|Rank by AI Quality Score| B[Buyer Interface]
