### Top 3 prioritised recommendations
*Each impact assumes the segment's failure rate falls by 20%; impacts overlap and must not be added.*

**1. Cut cancellations in the Electronics category group**  
**Evidence:** Electronics orders cancel at 46% vs 36% overall (84,157 cancelled orders).  
**Action:** Check stock availability, price errors and delivery promises for the top categories in this group.  
**Impact:** about 16,831 orders recovered, worth PKR 181.6M to PKR 323.6M (base PKR 252.6M).  
**How to prove it:** pilot on a random half of the segment and compare completion rates (A/B test).

**2. Cut cancellations on high-value orders (25K+ PKR)**  
**Evidence:** Orders of 25K PKR or more cancel at 62% vs 36% overall; each doubling of order value multiplies the odds by 1.10 (95% CI 1.08-1.12).  
**Action:** Add a verification step for large baskets (confirmation call or SMS, address and payment check) and reserve stock early. Pilot on high-value orders only.  
**Impact:** about 5,424 orders recovered, worth PKR 186.3M to PKR 221.3M (base PKR 203.8M).  
**How to prove it:** pilot on a random half of the segment and compare completion rates (A/B test).

**3. Cut cancellations on Payaxis orders**  
**Evidence:** Payaxis orders cancel at 66% vs 36% overall (44,837 cancelled orders). Adjusted odds ratio 35.4 (95% CI 32.6-38.5).  
**Action:** Audit the checkout and payment flow for this method (failed or abandoned payments recorded as cancellations?), add payment retry / resume, and pull gateway failure logs to confirm the cause. The dataset has no cancellation-reason field, so confirm the cause before building anything.  
**Impact:** about 8,967 orders recovered, worth PKR 84.8M to PKR 117.0M (base PKR 100.9M).  
**How to prove it:** pilot on a random half of the segment and compare completion rates (A/B test).

**Also considered (supported, not in top 3):** Cut refunds on cod orders (base PKR 35.7M).

Discount cap: see the break-even table in section 8.