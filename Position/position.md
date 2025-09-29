# 🎯 CSS Positioning – Interview Ready Notes

## 1. `static` (default)
- Elements are positioned according to normal document flow.  
- `top`, `left`, `bottom`, `right` values are **not applied**.  

---

## 2. `relative`
- Positioned **relative to its normal position**.  
- `top`, `left`, `right`, `bottom` shift the element **without removing it from the flow**.  

---

## 3. `absolute`
- Removed from the **document flow**.  
- Positioned relative to the **nearest positioned ancestor** (not `static`).  
- If no such ancestor exists, it’s positioned relative to `<html>` (the initial containing block).  
- Relative in parent and Absolute in child is a most often use case.
- Absolute position will always take one non-static parent as reference.

---

## 4. `fixed`
- Removed from the flow.  
- Positioned relative to the **viewport** (stays fixed when scrolling).  
- Commonly used for **sticky headers, footers, or floating buttons**.  

---

## 5. `sticky`
- Hybrid between **relative** and **fixed**.  
- Behaves like `relative` until a **scroll threshold** is reached, then sticks like `fixed`.  
- Requires a defined threshold (`top`, `left`, etc.) and depends on the **parent’s scroll area**.  
