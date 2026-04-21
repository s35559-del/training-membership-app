# Training Membership Plan Management System

Java console application for managing different membership plans.

## Implemented features
- abstract class `MembershipPlan`
- interfaces: `Billable`, `RemoteAccess`, `Freezable`
- subclasses:
  - `GymMembershipPlan`
  - `PersonalTrainingPlan`
  - `OnlineCoachingPlan`
  - `CorporateWellnessPlan`
- polymorphic price calculation
- interface-based extra operations with `instanceof`

## Run
javac src/*.java
java -cp src Main