# Brazilian E-Commerce Analytics Portfolio

## Project Overview
This project demonstrates a **medallion architecture pipeline** in **Microsoft Fabric** using a publicly available Brazilian e-commerce dataset.  

The pipeline is designed to:  

- Ingest raw CSV data into **Bronze tables**  
- Clean, type-cast, and standardize data into **Silver tables**  
- Build analytics-ready **Gold fact and dimension tables**  
- Enable seamless reporting in **Power BI**  

---

## Dataset
**Source:** [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)  

**Included tables:**

- `customers`  
- `orders`  
- `order_items`  
- `products`  
- `payments`  

---

## Architecture
**Medallion Layers:**

