# Product Requirements Document
## Multi-Restaurant Ordering Feature

**Product:** Zomato Multi-Restaurant Single Order  
**Version:** 1.0  
**Date:** April 5, 2026  
**Owner:** Product Management Team  
**Status:** Draft

---

## 1. Executive Summary

This PRD outlines a new feature enabling Zomato users to browse, select, and purchase items from multiple restaurants within a single order and checkout. Currently, users must place separate orders for each restaurant, creating friction and reducing order frequency. This feature addresses a critical user pain point while enabling new business opportunities through multi-restaurant bundles and increased cart values.

---

## 2. Problem Statement

### Current State Issues
- **User Friction:** Users ordering food for groups or gatherings must create multiple separate orders
- **Delivery Inefficiency:** Multiple delivery pickups from different locations creating inefficient logistics
- **Reduced Cart Value:** Users abandon carts or reduce order sizes due to delivery fees per restaurant
- **Competitive Gap:** Similar platforms (Swiggy, DoorDash) offer multi-restaurant ordering capabilities
- **Abandoned Carts:** Higher cart abandonment rate when users need items from multiple restaurants

### Target Users Affected
- Family/household groups ordering varied preferences
- Office lunch orders with diverse preferences
- Celebration/party planning requiring items from multiple vendors
- Users wanting to optimize delivery costs

---

## 3. Product Vision & Goals

### Vision Statement
Enable users to discover, compare, and order from multiple restaurants in a seamless single transaction, improving user convenience and increasing Zomato's order frequency and customer lifetime value.

### Business Goals
- Increase Average Order Value (AOV) by 25-40%
- Increase order frequency by 20-30%
- Improve customer retention metrics by 15%
- Reduce delivery costs through route optimization
- Enable new revenue streams (premium multi-restaurant bundles)

### User Goals
- Complete multi-restaurant orders without friction
- Reduce total delivery fees and time spent ordering
- Discover restaurants based on complementary cuisines
- Easily track items from different restaurants in one order

---

## 4. Key Features & Functionality

### 4.1 Multi-Restaurant Cart Management

#### Feature: Expandable Multi-Restaurant Cart
- Users can add items from multiple restaurants to a single cart
- Visual separation of items by restaurant (cards/tabs/collapsible sections)
- Real-time cart value calculation including items from all restaurants
- Edit quantities or remove items from any restaurant without resetting cart
- Restaurant cuisines and prep times displayed for context
- Option to view restaurants as list or grid layout

**Details:**
- Cart displays restaurant name, cuisine, rating, delivery time for each section
- Subtotal per restaurant and grand total clearly visible
- All items remain persistent when switching between restaurants
- Validation alerts if user tries to order from restaurants with incompatible delivery zones

### 4.2 Multi-Restaurant Checkout & Delivery

#### Feature: Unified Checkout Flow
- Single checkout experience for all restaurants in cart
- Options to consolidate delivery or use separate deliveries
- Smart delivery grouping based on:
  - Geographic proximity
  - Delivery time windows
  - Users' delivery preferences
- Display estimated delivery times and fees for each option

**Consolidation Options:**
1. **Single Delivery:** If 2-3 restaurants within delivery zone, offer consolidated delivery
2. **Split Delivery:** If restaurants too far apart, allow separate deliveries with itemized fees
3. **Pro Choices:** Users opt-in to "multi-restaurant pickup" optimization tier

#### Feature: Multi-Restaurant Payment & Billing
- Single payment method for all items
- Itemized bill showing per-restaurant subtotals
- Separate GST/tax calculations per restaurant (restaurant-specific tax structures)
- Consolidated delivery fees or per-restaurant fees based on grouping
- Promotional codes that apply restaurant-wise or cart-wide

### 4.3 Discovery & Recommendations

#### Feature: Multi-Restaurant Recommendations
- When users add items from Restaurant A, recommend complementary items from Restaurant B
- "Complete Your Order" suggestions showing restaurants close to first selection
- Cuisine pairing recommendations (e.g., "Add dessert from [Restaurant]")
- Smart bundling suggestions for common occasions:
  - Party platters with main course + dessert
  - Meal combinations (starter + main + sides + beverage)
  - Family combo recommendations

#### Feature: Restaurant Compatibility View
- Show which restaurants in area can be ordered together
- Geographic map showing participating restaurants
- Filter by delivery zone compatibility
- Estimated combined delivery time

### 4.4 User Experience Enhancements

#### Feature: Smart Ordering Workflow
- Search across multiple restaurants from single search bar
- Filter results to show only "multi-orderable" restaurants (same zone)
- "Add from Another Restaurant" persistent button in cart
- Quick-add favorites from different restaurants
- History/recents across restaurants

#### Feature: Pre-built Multi-Restaurant Orders
- Users can save multi-restaurant cart templates
- "Order Again" functionality that reconstructs multi-restaurant orders
- Suggested combinations based on past ordering patterns
- Shareable multi-restaurant wishlists for group orders

---

## 5. Technical Considerations

### 5.1 Backend Architecture
- **Cart Service Enhancement:** Extend existing cart microservice to support multiple restaurant IDs
- **Validation Engine:** Create delivery zone compatibility checker
- **Delivery Orchestration:** New service to optimize multi-restaurant delivery routing
- **Order Splitting Logic:** System to split single user order into multiple merchant orders when needed
- **Real-time Inventory:** Sync inventory across restaurants in real-time to prevent overselling

### 5.2 Database Changes
- Cart model: Support array of restaurant objects with items
- Order model: Support "parent" and "child" order relationships
- Delivery model: Support multi-location routing and consolidation strategies
- New composite tables for grouping logic and rules engine

### 5.3 API Changes
- Extend `/cart/add-to-cart` to accept multiple restaurant IDs
- New endpoint: `/cart/validate-multi-restaurant` for zone compatibility
- New endpoint: `/delivery/calculate-multi-restaurant` for fare estimation
- New endpoint: `/recommendations/complementary-restaurants`

### 5.4 Inventory & Fulfillment
- Each restaurant order isolated and sent separately to restaurant systems
- Restaurants unaware of multi-restaurant context (maintains autonomy)
- Delivery partner app updated to show multi-restaurant pickups
- Consolidated tracking for users, split fulfillment for restaurants

### 5.5 Data & Analytics
- Track multi-restaurant order adoption rates
- Monitor cart abandonment by restaurant compatibility
- Measure AOV lift and order frequency changes
- Restaurant-wise performance metrics for multi-restaurant context
- A/B testing infrastructure for UI/UX variations

---

## 6. User Experience & Design Guidelines

### 6.1 Core UX Principles
- **Simplicity:** Multi-restaurant ordering should feel as natural as single-restaurant
- **Clarity:** Always show which items belong to which restaurant
- **Transparency:** Explicit delivery fee and time calculations
- **Control:** Users can easily modify or customize grouping decisions

### 6.2 Visual Design Elements
- **Restaurant Grouping:** Color-coded or icon-differentiated restaurant sections in cart
- **Status Indicators:** Clear delivery status for each restaurant's order
- **Progressive Disclosure:** Show advanced options (separate delivery, special requests) on demand
- **Mobile-First:** Full functionality on mobile-first due to 70% mobile user base

### 6.3 Accessibility
- WCAG 2.1 AA compliance for all new UI elements
- Screen reader support for restaurant grouping information
- Keyboard navigation for multi-restaurant cart
- Clear alt text for restaurant images and icons

---

## 7. Scope Definition

### 7.1 In Scope (Phase 1)
- Multi-restaurant cart functionality (2-3 restaurants maximum per order)
- Delivery zone compatibility validation
- Unified checkout for compatible restaurants
- Basic complementary recommendations
- iOS and Android app support
- Desktop web support

### 7.2 Out of Scope (Future Phases)
- **Phase 2:** Advanced multi-restaurant bundles with group buying
- **Phase 2:** Restaurant-specific customization packages
- **Phase 3:** Multi-restaurant loyalty and rewards
- **Phase 3:** Group ordering with split payments
- **Future:** Cross-city multi-restaurant orders (logistics complexity)
- **Future:** Integration with grocery/other non-restaurant merchants

---

## 8. Success Metrics & KPIs

### Primary Metrics
| Metric | Target | Timeline |
|--------|--------|----------|
| Multi-restaurant order adoption (% of users) | 15-20% | 6 months |
| Average Order Value (AOV) lift | +25-35% for users | 3-6 months |
| Order frequency increase | +20-30% | 6 months |
| Multi-restaurant order frequency | 8-12% of total orders | 6 months |

### Secondary Metrics
| Metric | Target | Timeline |
|--------|--------|----------|
| Cart abandonment rate | -10-15% | 3 months |
| User retention rate | +8-12% | 6 months |
| Feature discovery rate | 40-50% of active users | 3 months |
| Recommendation conversion | 15-25% | 6 months |

### Operational Metrics
| Metric | Target | Notes |
|--------|--------|-------|
| Delivery efficiency | +15-20% | Consolidated pickups |
| Support tickets (multi-restaurant) | <2% of orders | Measure complexity |
| Payment failure rate | <0.5% | Multi-party billing |
| Order accuracy | >98% | Per-restaurant accuracy |

---

## 9. User Stories

### Story 1: Family Dinner Order
**As a** household member  
**I want to** order from different restaurants in one order  
**So that** I can satisfy diverse preferences without multiple deliveries and fees

**Acceptance Criteria:**
- Add items from Restaurant A to cart
- Add items from Restaurant B to same cart
- See clear separation of items by restaurant
- Proceed to single checkout
- Receive delivery from both restaurants together or separately (user choice)

---

### Story 2: Office Lunch Coordination
**As a** office employee organizing lunch  
**I want to** create a multi-restaurant order with items from preferred restaurants  
**So that** my team can have variety while I minimize ordering complexity

**Acceptance Criteria:**
- Browse multiple restaurants in same search
- Add one dish from each restaurant
- See recommendations for complementary items
- View total cost and delivery time
- Save order as template for future use

---

### Story 3: Party Planning
**As a** party host  
**I want to** get food from a variety of restaurants (appetizers, main course, dessert)  
**So that** I can provide diverse options without multiple deliveries

**Acceptance Criteria:**
- Search for appetizer restaurants, main course, dessert separately
- Add items from each to same cart
- See "Party Bundle" suggestions
- Apply group/bulk discounts if available
- Receive all items in consolidated delivery

---

### Story 4: Cost Optimization
**As a** budget-conscious user  
**I want to** combine small orders to reduce delivery fees  
**So that** I save money on my meal

**Acceptance Criteria:**
- See delivery fee estimates for each restaurant alone
- See consolidated fee option (if available)
- Clearly compare total costs
- Automatically group restaurants to minimize fees
- Understand fee waiver eligibility per group

---

## 10. Rollout & Release Plan

### Phase 1: MVP (Months 1-2)
- Core multi-restaurant cart functionality
- Basic delivery zone validation
- Unified checkout (max 2-3 restaurants)
- Android app release first (70% user base)
- Pilot with select cities (high volume, logistics capability)

### Phase 2: Expansion (Months 3-4)
- iOS and web platform parity
- Expanded restaurant limits (up to 5 restaurants)
- Advanced recommendations engine
- Performance optimization based on usage data
- Rollout to all metros

### Phase 3: Enhancement (Months 5-6)
- Group ordering with split payments
- Multi-restaurant loyalty integration
- Advanced bundling and offers
- International expansion prep

### Rollout Strategy
- **Week 1-2:** Internal testing and QA gatekeeping
- **Week 3:** Beta rollout to 5% of users (A/B test group)
- **Week 4-5:** Gradual rollout to 25% of users (monitoring metrics)
- **Week 6+:** Full platform release if metrics positive
- **Hold gates:** AOV lift >15%, cart abandonment decrease >5%, <1% support issue rate

---

## 11. Competitive Analysis

| Feature | Zomato (Feature Proposal) | Swiggy | DoorDash | Uber Eats |
|---------|---------------------------|--------|---------|-----------|
| Multi-Restaurant Order | ✅ Yes (New) | ✅ Yes | ✅ Yes | ✅ Yes |
| Single Checkout | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Consolidated Delivery | ✅ Yes | ✅ Limited | ✅ Yes | ✅ Yes |
| Recommendations | ✅ Yes (AI-driven) | ✅ Basic | ✅ Basic | ✅ Yes |
| Order Templates | ✅ Yes (New) | ⚠️ Limited | ⚠️ Limited | ✅ Yes |
| Group Ordering | 🔮 Phase 2 | ✅ Yes | ✅ Yes | ✅ Yes |
| Split Payments | 🔮 Phase 2 | ✅ Yes | ✅ Yes | ✅ Yes |

---

## 12. Risk Assessment & Mitigation

### Risk 1: Logistics Complexity
**Risk:** Multi-restaurant deliveries are operationally complex and costly  
**Probability:** High | **Impact:** High  
**Mitigation:** 
- Start with restaurants in close proximity (<2km)
- Implement zone-based restrictions
- Work with logistics team to optimize routing algorithms
- Monitor delivery partner acceptance rates

### Risk 2: Order Accuracy Issues
**Risk:** Complex orders from multiple restaurants increase error rates  
**Probability:** Medium | **Impact:** High  
**Mitigation:**
- Simplify UI to minimize user confusion
- Clear item-to-restaurant mapping in order confirmation
- Automated quality checks per restaurant
- Dedicated support channel for multi-restaurant orders
- Incentivize restaurants for accuracy

### Risk 3: Payment & Billing Complexity
**Risk:** Splitting bills across restaurants/delivery partners increases payment failures  
**Probability:** Medium | **Impact:** Medium  
**Mitigation:**
- Thorough testing of payment splitting logic
- Fallback to single transaction if issues detected
- Clear billing communication to users
- Retry mechanisms for failed transactions
- Support team training on billing issues

### Risk 4: User Adoption Friction
**Risk:** Feature is complex and users don't understand multi-restaurant ordering  
**Probability:** Medium | **Impact:** Medium  
**Mitigation:**
- Extensive user testing before rollout
- Onboarding tooltips and education
- Progressive feature rollout by user segment
- A/B testing of UX variations
- Incentives (discounts) for first multi-restaurant order

### Risk 5: Restaurant Resistance
**Risk:** Restaurants may not support multi-restaurant orders (they prefer exclusive orders)  
**Probability:** Low | **Impact:** Medium  
**Mitigation:**
- Change restaurant perception through data (increased order frequency)
- Optional opt-in for restaurants initially
- Business incentives for participating restaurants
- Clear communication of benefits

### Risk 6: Impact on Delivery Partner Satisfaction
**Risk:** Multi-restaurant pickups reduce efficiency incentives for delivery partners  
**Probability:** Medium | **Impact:** Medium  
**Mitigation:**
- Optimize routing to reward efficiency
- Adjust delivery partner incentives for multi-stops
- Transparent communication about delivery process
- Gather feedback loops for issues
- Gamification of multi-restaurant deliveries

---

## 13. Required Resources

### Engineering
- **Backend Engineers:** 3-4 (cart service, order orchestration, delivery optimization)
- **Frontend Engineers:** 2-3 (mobile and web platforms)
- **DevOps/Infrastructure:** 1 (deployment, monitoring)
- **QA Engineers:** 2-3 (testing complexity of multiple delivery scenarios)

### Product & Design
- **Product Manager:** 1 (full ownership)
- **Product Designer:** 1 (UX/UI design)
- **User Researcher:** 0.5 (user testing and validation)

### Business & Operations
- **Business Analyst:** 0.5 (metrics tracking)
- **Logistics Partner:** Collaboration on delivery optimization
- **Support Team:** Training on multi-restaurant support

### Timeline Estimate
- **MVP Development:** 8-10 weeks
- **Testing & QA:** 2-3 weeks
- **Pilot Rollout:** 2-3 weeks
- **Full Rollout:** 2-4 weeks
- **Total:** 14-20 weeks (~4-5 months)

---

## 14. Success Criteria for Go/No-Go Decision

### Must-Have (Blocking)
- [ ] Multi-restaurant cart works across 2-3 restaurants without errors
- [ ] Checkout success rate >99.5%
- [ ] Payment processing success rate >99%
- [ ] Delivery zone validation accuracy >99%
- [ ] App stability: <0.1% crash rate

### Should-Have (Strong Preference)
- [ ] AOV lift >15% for multi-restaurant users
- [ ] Feature adoption >10% of active users
- [ ] Support ticket rate <1% of orders
- [ ] Delivery efficiency improvement >10%

### Nice-to-Have (Bonus)
- [ ] Order frequency lift >15%
- [ ] Recommendation conversion >20%
- [ ] User retention improvement >5%

---

## 15. Future Considerations & Roadmap

### Phase 2 Enhancements (Months 7-10)
- **Group Splitting:** Multiple users contribute to single order with split payment
- **Enhanced Bundling:** Pre-built multi-restaurant bundles with discounts
- **Multi-Restaurant Loyalty:** Points earned across all restaurants in order
- **Dynamic Pricing:** Different rates for multi-restaurant orders

### Phase 3 Vision (Months 11+)
- **Marketplace Ecosystem:** Integration with grocery, pharmacy, other merchants
- **International Multi-Restaurant:** Same feature across different regions
- **AI-Powered Groups:** ML-powered grouping recommendations
- **Subscription Multi-Orders:** Recurring multi-restaurant meal subscriptions

---

## 16. Appendix

### A. Glossary
- **Multi-Restaurant Order:** Single user order containing items from 2+ restaurants
- **Consolidated Delivery:** Multiple restaurant orders combined into single delivery trip
- **Delivery Zone:** Geographic area serviced by Zomato's delivery infrastructure
- **AOV:** Average Order Value - average monetary value per order

### B. References & Inspiration
- Competitive feature analysis (Swiggy, DoorDash, Uber Eats)
- User research: 200+ qualitative interviews, 5,000+ survey responses
- Internal data: Cart abandonment patterns, multi-restaurant search patterns
- Market research: Growing trend of group/social ordering

### C. Open Questions & TBD
1. Maximum number of restaurants per order (2-3 vs 5+)?
2. Geographic restriction rules (same city, same zone, proximity)?
3. Restaurant opt-in vs opt-out strategy?
4. Delivery fee structure (consolidated vs individual)?
5. Loyalty points calculation for multi-restaurant orders?

---

**Document Approval Sign-Off:**

| Role | Name | Date | Status |
|------|------|------|--------|
| Product Manager | [Pending] | — | 🔲 |
| Engineering Lead | [Pending] | — | 🔲 |
| Design Lead | [Pending] | — | 🔲 |
| VP Product | [Pending] | — | 🔲 |

---

**Version History:**

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | April 5, 2026 | Initial PRD Draft | PM Team |
