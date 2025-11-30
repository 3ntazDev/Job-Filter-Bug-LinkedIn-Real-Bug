<div align="center">

# 🐛 LinkedIn iOS Bug Report

### Real-World Bug Discovery & Professional QA Documentation

[![iOS](https://img.shields.io/badge/iOS-18-000000?style=for-the-badge&logo=apple&logoColor=white)](https://www.apple.com/ios)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-App-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com)
[![Testing](https://img.shields.io/badge/Testing-Manual-FF6B6B?style=for-the-badge&logo=testing-library&logoColor=white)](https://github.com)
[![Status](https://img.shields.io/badge/Status-Reported_to_LinkedIn-yellow?style=for-the-badge)](https://github.com)
[![Bug](https://img.shields.io/badge/Real_Bug-Verified-red?style=for-the-badge&logo=bug&logoColor=white)](https://github.com)

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=28&pause=1000&color=0077B5&center=true&vCenter=true&width=600&lines=Professional+QA+Engineer;Manual+%26+Automation+Testing;Real+Bug+Hunter+%F0%9F%94%8D;Quality+Assurance+Expert;Reported+to+LinkedIn+%E2%9C%85" alt="Typing SVG" />

---

### 👨‍💻 **Fahad Alghamdi** | QA Software Engineer

</div>

---

## 📊 Project Highlights

```
┌─────────────────────────────────────────────────────────┐
│  🎯 Project: LinkedIn iOS App Testing                  │
│  📱 Primary Platform: iPhone 14 – iOS 18               │
│  🖥️ Additional Testing: PC & iPad 10                   │
│  🧪 Testing: Manual Functional Testing                 │
│  🐞 Bugs Found: 1 Real Production Bug (iOS Only)       │
│  ✅ Test Cases: 2 (1 Failed, 1 Passed)                 │
│  📅 Discovery Date: November 2025                      │
│  📧 Status: Reported to LinkedIn Support               │
│  ⏳ Response: Awaiting Official Feedback               │
└─────────────────────────────────────────────────────────┘
```

> **🔴 REAL BUG ALERT:** This bug is currently active in the LinkedIn iOS production app and affects iPhone users. The bug was tested and **NOT present** on PC and iPad 10 - appears to be **iOS-specific**.

---

## 🚨 Bug Status & Timeline

<table>
<tr>
<td width="50%" align="center">

### 📅 **Discovery Timeline**

| Date | Event |
|------|-------|
| **Nov 2025** | 🔍 Bug Discovered |
| **Nov 30, 2025** | 📝 Bug Documented |
| **Nov 30, 2025** | 📧 Reported to LinkedIn |
| **Current** | ⏳ Awaiting Response |

</td>
<td width="50%" align="center">

### 🎯 **Current Status**

```diff
! 🔴 BUG STATUS: ACTIVE
! 📧 REPORTED TO: LinkedIn Support
! ⏳ RESPONSE: PENDING
! 🔄 REPRODUCIBLE: YES (100%)
```

</td>
</tr>
</table>

### ✅ Verification Proof

- ✅ **Reproduced multiple times** on iPhone 14, iOS 18
- ✅ **Documented with evidence** (screenshots available upon request)
- ✅ **Officially reported** to LinkedIn Support Team
- ✅ **Awaiting acknowledgment** from LinkedIn Engineering

> **Note to LinkedIn Team:** If you're reviewing this report, please reference Bug ID: **BR-2025-1129-01**

---

<div align="center">

## 🎯 What's Inside?

</div>

<table align="center">
<tr>
<td align="center" width="25%">

### 📋 Requirements
**RQ-2025-1129-01**

Clear requirement definition covering all scenarios

</td>
<td align="center" width="25%">

### 🧪 Test Cases
**2 Test Cases**

Comprehensive scenarios with expected results

</td>
<td align="center" width="25%">

### 🐛 Bug Reports
**BR-2025-1129-01**

Professional bug documentation with analysis

</td>
<td align="center" width="25%">

### 🔗 Traceability
**Full Matrix**

Complete requirement-to-bug tracking

</td>
</tr>
</table>

---

## 🗂️ Complete Documentation (All-in-One File)

This README contains the complete bug report documentation in a single file for easy reference:

```
📦 LinkedIn iOS Bug Report (Single File Documentation)
│
├── 📋 Section 1: Requirements
│   └── RQ-2025-1129-01: Job Filter must work in all scenarios
│
├── 🧪 Section 2: Test Cases  
│   ├── TC-2025-1129-01: Apply filter after selecting/removing person ❌
│   └── TC-2025-1129-02: Apply filter directly (no selection) ✅
│
├── 🐛 Section 3: Bug Reports
│   └── BR-2025-1129-01: Complete bug documentation with analysis
│
└── 🔗 Section 4: Traceability Matrix
    └── Requirement ↔ Test Case ↔ Bug Report mapping
```

> 📝 **Note:** All documentation sections (Requirements, Test Cases, Bug Report, and Traceability Matrix) are included in this single README file for convenience and easy sharing.

---

## 🐛 The Bug

<div align="center">

### **Job Filter Failure After Selecting & Removing People**

### ⚠️ **REAL BUG - CURRENTLY ACTIVE IN PRODUCTION**

![Status](https://img.shields.io/badge/Status-Reported_to_LinkedIn-FFA500?style=flat-square)
![Response](https://img.shields.io/badge/Response-Pending-yellow?style=flat-square)
![Verification](https://img.shields.io/badge/Verified-100%25_Reproducible-red?style=flat-square)

</div>

> **⚠️ IMPORTANT:** This is a **REAL, ACTIVE BUG** currently existing in the LinkedIn iOS application. It has been officially reported to LinkedIn's support team and we are awaiting their response. This is NOT a hypothetical or educational example.

```diff
- ❌ ACTUAL RESULT: "Page not available" error after selecting then removing people
+ ✅ EXPECTED RESULT: Job filters load successfully in all scenarios
! ⚠️ SEVERITY: Medium | PRIORITY: P2
! 📍 STATUS: Reported to LinkedIn - Response Pending
```

> **The Issue:** When users select a person from LinkedIn search results, then remove that person, and finally attempt to apply Job Filter, the application displays a "Page not available" error. However, if users apply the Job filter directly without selecting/removing people first, it works perfectly fine. This indicates a **filter state management issue** in the iOS app.

---

## 🔄 Reproduction Steps

```mermaid
graph TB
    A[📱 Open LinkedIn] --> B[🔍 Search]
    B --> C[👤 Select Person]
    C --> D[❌ Remove Person]
    D --> E[🎛️ Apply Job Filter]
    E --> F[🚨 ERROR: Page Not Available]
    
    A --> G[🔍 Search]
    G --> H[🎛️ Apply Job Filter Directly]
    H --> I[✅ SUCCESS: Jobs Load]
    
    style A fill:#0077B5,color:#fff
    style B fill:#0077B5,color:#fff
    style C fill:#0077B5,color:#fff
    style D fill:#FFA500,color:#fff
    style E fill:#FFA500,color:#fff
    style F fill:#FF0000,color:#fff
    style G fill:#0077B5,color:#fff
    style H fill:#0077B5,color:#fff
    style I fill:#00C853,color:#fff
```

### 🔴 Scenario 1: Bug Occurs (FAILED ❌)

**Test Case ID:** TC-2025-1129-01

1. 📱 **Launch** LinkedIn app on iPhone 14 (iOS 18)
2. 🔍 **Search** for job title or people using search bar
3. ✅ **Select** one person from search results
4. ❌ **Remove** the selected person
5. 🎛️ **Apply** Job Filter option
6. 🚨 **ERROR APPEARS:** "Page not available"

**Result:** ❌ **FAILED** - Bug reproduced successfully

---

### ✅ Scenario 2: Works Fine (PASSED ✅)

**Test Case ID:** TC-2025-1129-02

1. 📱 **Launch** LinkedIn app on iPhone 14 (iOS 18)
2. 🎛️ **Apply** Job Filter directly without selecting any people
3. ✅ **SUCCESS:** Job Filter page loads correctly

**Result:** ✅ **PASSED** - No errors when applied directly

---

### 🔑 Key Finding:
- ❌ **Bug occurs:** Select Person → Remove Person → Apply Job Filter = **Error**
- ✅ **Works fine:** Apply Job Filter directly (no selection/removal) = **Success**

---

## 📈 Impact Analysis

<table>
<tr>
<td width="50%">

### 👥 User Impact
- Broken job search workflow **on iOS devices**
- Poor user experience when exploring profiles first
- Potential loss of job applications
- User frustration and confusion
- Forces users to restart search
- **iOS users specifically affected**

</td>
<td width="50%">

### 💼 Business Impact
- Affects thousands of **iOS users specifically**
- Decreased engagement metrics on iOS platform
- Potential revenue loss from job applications
- Brand reputation concerns
- Negative App Store reviews possible
- **Platform-specific issue** requiring iOS team attention

</td>
</tr>
</table>

---

## 🔍 Root Cause Analysis

```python
# Hypothetical Root Cause
def apply_job_filter(user_selection_history, current_filter):
    """
    Issue: App doesn't properly clear selection state after removal
    """
    if user_selection_history.has_selected_and_removed():
        # ❌ State pollution: Removed person still in memory
        # App tries to apply job filter with corrupted state
        return "Page not available"  # Error state
    elif user_selection_history.is_clean():
        # ✅ Works fine: Clean state, no history
        return filtered_job_results

# The problem:
# 1. User selects person → state is stored
# 2. User removes person → state is NOT properly cleared
# 3. User applies job filter → corrupted state causes routing error
```

**Analysis:** The issue appears to be a **state management problem**. When users select a person and then remove them, the app fails to properly clean up the selection state. This leaves residual data in memory that conflicts with the job filter routing, resulting in a "Page not available" error. The app should completely reset the filter state when a selection is removed, but currently it does not.

**Technical Details:**
- **Root Cause:** Incomplete state cleanup after removing selected people
- **Affected Component:** Filter state management / Routing logic (iOS-specific)
- **Trigger Condition:** Select → Remove → Apply different filter
- **Why it works directly:** No previous state pollution when applying filter fresh
- **Platform Specificity:** Bug only occurs on iOS - tested on PC and iPad 10 with no issues
- **Scope:** iPhone-specific bug, not affecting web or iPad versions

---

## 📊 Testing Metrics

<div align="center">

| Metric | Value | Status |
|:------:|:-----:|:------:|
| **Test Cases Executed** | 2 | ✅ |
| **Test Cases Passed** | 1 | ✅ |
| **Test Cases Failed** | 1 | ❌ |
| **Pass Rate** | 50% | ⚠️ |
| **Bugs Found** | 1 | 🐛 |
| **Reproducibility** | 100% | 🎯 |
| **Requirements Coverage** | 100% | ✅ |

</div>

---

## 📋 Detailed Requirements

### Requirement ID: RQ-2025-1129-01

**Description:** User can apply Job Filter without errors in all scenarios:

<table>
<tr>
<th>Scenario</th>
<th>Expected Behavior</th>
<th>Actual Result</th>
<th>Status</th>
</tr>
<tr>
<td>1. Applying Job Filter directly without selecting people</td>
<td>Job Filter loads successfully</td>
<td>✅ Works correctly</td>
<td>✅ Pass</td>
</tr>
<tr>
<td>2. Selecting a person, removing them, then applying Job Filter</td>
<td>Job Filter loads successfully</td>
<td>❌ "Page not available" error</td>
<td>❌ Fail</td>
</tr>
</table>

---

## 🧪 Test Cases Details

### Test Case 1: TC-2025-1129-01 ❌

| Field | Details |
|-------|---------|
| **Test Case ID** | TC-2025-1129-01 |
| **Requirement ID** | RQ-2025-1129-01 |
| **Test Case Name** | Apply Job Filter after selecting/removing person |
| **Preconditions** | User is logged in to LinkedIn iOS App |
| **Priority** | High |
| **Status** | ❌ **FAILED** |

**Steps:**
1. Open LinkedIn app on iPhone 14 – iOS 18
2. Search for a job title or people
3. Select one person
4. Remove the selected person
5. Apply Job Filter

**Expected Result:** Job Filter page loads correctly, no error

**Actual Result:** "Page not available" error appears

---

### Test Case 2: TC-2025-1129-02 ✅

| Field | Details |
|-------|---------|
| **Test Case ID** | TC-2025-1129-02 |
| **Requirement ID** | RQ-2025-1129-01 |
| **Test Case Name** | Apply Job Filter directly (no people selected) |
| **Preconditions** | User is logged in to LinkedIn iOS App |
| **Priority** | High |
| **Status** | ✅ **PASSED** |

**Steps:**
1. Open LinkedIn app
2. Apply Job Filter without selecting any people

**Expected Result:** Job Filter page loads correctly, no error

**Actual Result:** Job Filter page loads correctly ✅

---

## 🐛 Complete Bug Report

### Bug ID: BR-2025-1129-01

| Field | Details |
|-------|---------|
| **Bug ID** | BR-2025-1129-01 |
| **Bug Name** | Job Filter Error After Selecting & Removing People |
| **Reporter** | Eng. Fahad Alghamdi — QA Software Engineer |
| **Submit Date** | 30-Nov-2025 |
| **Platform** | Mobile – LinkedIn iOS App |
| **Operating System** | iOS 18 (latest) |
| **Device** | iPhone 14 |
| **Cross-Platform Testing** | Also tested on PC (✅ Works) & iPad 10 (✅ Works) |
| **Platform Specificity** | **iOS-only bug** - Not present on other platforms |
| **Severity** | Medium |
| **Priority** | P2 — Should be addressed in upcoming release |
| **Status** | 🔴 Active / Reported to LinkedIn |
| **Reproducibility** | 100% — Occurs every time |
| **Bug Type** | Functional Bug / State Management Issue |

### Summary
Job filtering fails after selecting a person, removing them, then applying Job Filter, showing "Page not available" error.

### Steps to Reproduce
1. Open LinkedIn iOS App on iPhone 14 – iOS 18
2. Use the search bar to search for a job title or specific people
3. Select one person from the search results
4. Remove the selected person
5. Apply the Job Filter option
6. Observe the response: "Page not available" error appears
7. (Optional) Apply Job Filter directly without selecting people → should succeed ✅

### Expected Result
Job Filter page loads correctly in all scenarios:
- Applying Job Filter directly without selecting people ✅
- Selecting then removing people before applying Job Filter ✅

No error page should appear, and filters should behave consistently.

### Actual Result
Error occurs only when a person is selected then removed before applying Job Filter:
- "Page not available" appears ❌
- Applying Job Filter directly without selecting people works correctly ✅

### Screenshots
Will be provided upon request

### Assigned To
LinkedIn iOS Engineering Team (suggested)

### Impact Analysis
This issue disrupts job search usability and may affect thousands of users who explore profiles before searching for jobs **on iOS devices specifically**. Leads to loss of navigation flow, user frustration, and potential decrease in job application conversion rates. **Cross-platform testing confirmed this is an iOS-specific issue** - the same functionality works correctly on PC and iPad 10.

---

## 🔗 Traceability Matrix

<div align="center">

### Complete Requirement-to-Bug Mapping

</div>

| Requirement ID | Test Case ID | Bug ID | Status |
|:--------------:|:------------:|:------:|:------:|
| RQ-2025-1129-01 | TC-2025-1129-01 | BR-2025-1129-01 | ❌ Failed → 🐛 Bug Found |
| RQ-2025-1129-01 | TC-2025-1129-02 | None | ✅ Passed |

```
┌──────────────────────────────────────────────────────────┐
│  📋 Requirement: RQ-2025-1129-01                         │
│  Job Filter must work in all scenarios                   │
│                                                           │
│  ├── 🧪 Test Case: TC-2025-1129-01                       │
│  │   └── Status: ❌ FAILED                               │
│  │       └── 🐛 Bug: BR-2025-1129-01 (Documented)        │
│  │                                                        │
│  └── 🧪 Test Case: TC-2025-1129-02                       │
│      └── Status: ✅ PASSED                                │
│          └── No bugs found                                │
└──────────────────────────────────────────────────────────┘
```

**Coverage Summary:**
- ✅ Requirements Covered: 1/1 (100%)
- ✅ Test Cases Created: 2/2 (100%)
- ✅ Bugs Documented: 1/1 (100%)
- ✅ Traceability: Complete

---

## 🛠️ Testing Environment

<div align="center">

![iPhone](https://img.shields.io/badge/Device-iPhone_14-999999?style=flat-square&logo=apple&logoColor=white)
![iOS](https://img.shields.io/badge/OS-iOS_18-000000?style=flat-square&logo=ios&logoColor=white)
![iPad](https://img.shields.io/badge/Device-iPad_10-999999?style=flat-square&logo=apple&logoColor=white)
![PC](https://img.shields.io/badge/Platform-PC-0078D4?style=flat-square&logo=windows&logoColor=white)
![LinkedIn](https://img.shields.io/badge/App-LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)
![Method](https://img.shields.io/badge/Method-Manual_Testing-FF6B6B?style=flat-square)

</div>

### Primary Testing Environment (Bug Found Here ❌)

| Component | Specification |
|-----------|--------------|
| 📱 **Device** | iPhone 14 |
| 💾 **OS Version** | iOS 18 (Latest) |
| 📲 **Application** | LinkedIn iOS App (Latest Version) |
| 🐛 **Bug Status** | ❌ **REPRODUCED** - Bug exists on this platform |
| 🧪 **Testing Type** | Manual Functional Testing |
| 📅 **Test Date** | November 30, 2025 |
| 👨‍💻 **Tester** | Fahad Alghamdi - QA Software Engineer |

### Additional Cross-Platform Testing (No Bug Found ✅)

| Platform | Status | Notes |
|----------|--------|-------|
| 💻 **PC (Web)** | ✅ **No Bug Found** | Feature works correctly - not included in final report |
| 📱 **iPad 10** | ✅ **No Bug Found** | Feature works correctly - not included in final report |
| 📱 **iPhone 14 (iOS 18)** | ❌ **Bug Confirmed** | Primary bug location - **iOS-specific issue** |

### 🔍 Cross-Platform Analysis

```diff
+ ✅ PC (Web Browser): Job Filter works correctly in all scenarios
+ ✅ iPad 10: Job Filter works correctly in all scenarios  
- ❌ iPhone 14 (iOS 18): Bug reproduced 100% of the time

! Conclusion: This is an iOS-specific bug affecting iPhone users
```

> **Important Note:** The bug was tested across multiple platforms (iPhone 14, iPad 10, and PC). The issue **only appears on iPhone 14 running iOS 18**, indicating this is an **iOS-specific bug**. The same functionality works perfectly on iPad 10 and PC web version. This report focuses exclusively on the iPhone platform where the bug was confirmed.

---

## 🎯 Skills Demonstrated

<div align="center">

![Manual Testing](https://img.shields.io/badge/Manual_Testing-Expert-blue?style=for-the-badge)
![Bug Reporting](https://img.shields.io/badge/Bug_Reporting-Professional-green?style=for-the-badge)
![Test Design](https://img.shields.io/badge/Test_Case_Design-Advanced-orange?style=for-the-badge)
![Analysis](https://img.shields.io/badge/Root_Cause_Analysis-Skilled-red?style=for-the-badge)
![Documentation](https://img.shields.io/badge/Documentation-Comprehensive-purple?style=for-the-badge)

</div>

- ✅ **Bug Identification** - Discovered real-world application issues through systematic testing
- ✅ **Test Case Design** - Created comprehensive test scenarios covering multiple paths
- ✅ **Documentation** - Professional bug report writing with complete details
- ✅ **Traceability** - Complete requirement-to-bug tracking system
- ✅ **Impact Analysis** - Business and user impact assessment
- ✅ **Root Cause Investigation** - Technical analysis and hypothesis formation
- ✅ **Comparative Testing** - Identified working vs. failing scenarios
- ✅ **Cross-Platform Testing** - Verified bug across iPhone, iPad, and PC
- ✅ **Platform-Specific Analysis** - Identified iOS-specific issue
- ✅ **State Management Understanding** - Recognized filter state issues

---

## 📂 How to Use This Documentation

### 🧑‍💻 **For QA Engineers**
```bash
1. Review requirements (RQ-2025-1129-01)
2. Execute both test cases (TC-2025-1129-01 & TC-2025-1129-02)
3. Analyze bug report (BR-2025-1129-01)
4. Track with traceability matrix
5. Learn from comparative testing approach
```

### 👨‍💼 **For Developers**
```bash
1. Read bug report for technical details
2. Follow reproduction steps (Scenario 1)
3. Compare with working scenario (Scenario 2)
4. Check root cause analysis for investigation hints
5. Reference expected vs actual behavior
```

### 📊 **For Product Managers**
```bash
1. Review impact analysis for business implications
2. Check severity (Medium) & priority (P2)
3. Assess user experience concerns
4. Plan sprint inclusion based on metrics
5. Use traceability for requirement validation
```

---

## 🎓 Professional QA Portfolio

This documentation represents:

- 📌 **Real-world production bug** discovered in live application
- 📌 **Active bug report** submitted to LinkedIn Support
- 📌 **Industry-standard** documentation practices
- 📌 **Complete traceability** from requirement to bug
- 📌 **Professional analysis** with business impact
- 📌 **Reproducible results** with verified evidence
- 📌 **Comparative testing** showing working vs. failing scenarios
- 📌 **Cross-platform validation** (iPhone, iPad, PC)
- 📌 **Platform-specific bug identification** (iOS-only issue)
- 📌 **NOT an educational example** - This is a real, ongoing case

### 🔴 **Disclaimer**

This is a **GENUINE BUG** that currently exists in the LinkedIn iOS application. All information provided is factual and based on real testing performed on iPhone 14 running iOS 18. The bug has been officially reported to LinkedIn's support team, and we are currently awaiting their response and resolution.

**This documentation serves as:**
- Professional evidence of QA skills
- Real-world bug hunting capability
- Cross-platform testing expertise
- Contribution to improving user experience
- Portfolio demonstration of testing expertise
- Example of systematic testing approach
- Proof of professional documentation standards
- Platform-specific issue identification

---

<div align="center">

## 📞 Contact & Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fahad_Alghamdi-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com)
[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your.email@example.com)

---

### ⭐ If you find this documentation valuable, please star this repository!

---

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=18&pause=1000&color=0077B5&center=true&vCenter=true&width=600&lines=Real+Production+Bug+%F0%9F%9A%A8;Reported+to+LinkedIn+Support+%E2%9C%85;Awaiting+Official+Response+%E2%8F%B3;Quality+is+never+an+accident+%F0%9F%8E%AF;%F0%9F%9A%80+Keep+Testing%2C+Keep+Improving!" alt="Footer Typing SVG" />

**Made with ❤️ by Fahad Alghamdi**

**🔴 ACTIVE BUG REPORT** | Reported to LinkedIn | Response Pending

© 2025 QA Testing Portfolio - Real Production Bug Documentation

---

> **Note to Recruiters & Hiring Managers:** This is a real, active bug discovered during professional testing. It demonstrates practical QA skills including bug discovery, systematic test case design, comparative analysis, **cross-platform testing**, comprehensive documentation, and official reporting to the product team. The bug showcases ability to identify edge cases, understand state management issues, isolate platform-specific problems, and provide actionable insights for development teams.

</div>
