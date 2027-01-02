# LogAura

**Wood supply chain management in C++**  
Third-semester Data Structures and Algorithms project by **Mahnoor Ali Bahadar** and **Malayika Tahir**.

[Source code](Final%20Code.cpp) · [Download the walkthrough (MP4)](https://github.com/MahnoorHayat34/LogAura-DSA/raw/refs/heads/main/LogAura-Menu-Walkthrough.mp4) · [Project poster](LogAura-Daylight.png)

## Watch the menu walkthrough



https://github.com/user-attachments/assets/c160e88c-0db9-4b6a-b7f7-d773b7fac9ca


LogAura is a console application for registering forests, tracking warehouse capacity, managing wood prices and scheduling deliveries. The project explores how the order in which data is stored affects the decisions a supply chain system makes.

## Try a delivery

1. Open **6 — Delivery & Transport** and select **1** to view the route network.
2. Select **5** and enter `Lahore` as the source and `Bahawalpur` as the destination.
3. The program returns **445 km**. In the sample graph, Lahore to Multan is 340 km and Multan to Bahawalpur is 105 km. These are simulation values.
4. Schedule two deliveries with **2**, process the first with **3**, then select **4** to see which delivery is still waiting.

![Delivery processing in the console](Delivery.png)

## What the data structures do

| Area | Implementation |
| --- | --- |
| Forests | A singly linked list stores records for sequential lookup. |
| Warehouses | A doubly linked list connects warehouses. A circular linked list stores stock entries. |
| Wood catalog | A binary search tree indexes wood types by ID. Inorder traversal lists them in ID order. Quick Sort orders the price view. |
| Inventory | An array stores records and a linear search finds a wood type. |
| Offers | A stack removes the most recently added offer first. |
| Deliveries | A circular queue processes scheduled deliveries in first-in, first-out order. |
| Routes | Dijkstra’s algorithm computes distances on a weighted graph. |
| Reports | The activity log uses a circular buffer. The summary shows inventory, offers and pending deliveries. |

![An offer reduces the sample price from $120 to $108](Pricing.png)

## Build and run

Open `Final Code.cpp` in a C++ IDE with C++11 or later enabled, or compile with GCC.

```sh
g++ -std=c++11 "Final Code.cpp" -o LogAura
```

Run `.\LogAura.exe` in Windows PowerShell or `./LogAura` on Linux. Use the number keys to select options and **0** to go back or exit.

## Scope and notes

- **8 — Save All Data** writes forests, warehouses and inventory to three text files in the working directory. Other records, including offers and pending deliveries, are session-only.
- The original statistics screen lists other sorting methods. The catalog menu calls Quick Sort. Merge Sort is defined separately in the source.
- The walkthrough replays captured console output with aligned table borders and a pointer for readability. The source file retains its original formatting. The poster illustrates the wider timber supply chain.

## Collaboration

This is Mahnoor’s portfolio copy of our joint semester project. [Malayika Tahir’s project repository](https://github.com/malayikatahir-ux/LogAura-Wood-Supply-Chain-DSA-) contains the shared source and her documentation.
