# Root Cause Analysis (RCA) Template - QESL Onboarding Failure

## 0. ONBOARDING REQUEST COUNTING AND FAILURE DEFINITION

**Purpose:** Define how to identify, count, and track all onboarding attempts for accurate failure rate calculation and analysis.

### 0.1 Onboarding Request Identification

An onboarding request is any attempt to associate an ESL with an AP, regardless of the initiation source. All onboarding attempts must be counted and tracked.

**Onboarding Request Sources:**

1. **CLI-Initiated Requests:**
   - Search ME Console Log for CLI commands:
     - `associate_esl <ap-bd-addr> <esl-bd-addr> <egid> <eiid> <advInterval-fastConnTimeout>`
     - `associate_multi_esl <esl count> <ap1-bd-addr> <esl1-bd-addr> <esl1 egid> <esl1 eiid> <esl1 advInterval-fastConnTimeout>...`
   - **Counting Rule for associate_multi_esl:**
     - Count = value of `<esl count>` parameter
     - Example: `associate_multi_esl 5 ...` counts as 5 onboarding requests
   - **Counting Rule for associate_esl:**
     - Count = 1 onboarding request per command

2. **Client-Initiated Requests:**
   - Search ME Console Log for client request handler:
     - Marker: `handle_client_request: event_type: 4`
   - **Important:** Only event_type 4 indicates an onboarding request
   - **Exclusion:** The following event_type values are NOT onboarding requests (different operations):
     - `handle_client_request: event_type: 40` - EXCLUDED
     - `handle_client_request: event_type: 41` - EXCLUDED
     - `handle_client_request: event_type: 42` - EXCLUDED
     - `handle_client_request: event_type: 43` - EXCLUDED
     - `handle_client_request: event_type: 44` - EXCLUDED
     - `handle_client_request: event_type: 45` - EXCLUDED
     - `handle_client_request: event_type: 46` - EXCLUDED
     - `handle_client_request: event_type: 47` - EXCLUDED
     - `handle_client_request: event_type: 48` - EXCLUDED
     - `handle_client_request: event_type: 49` - EXCLUDED
   - **Counting Rule:**
     - Count = 1 onboarding request per `event_type: 4` occurrence ONLY
     - DO NOT count any event_type values from 40-49

### 0.2 Total Onboarding Count Formula

```
Total Onboarding Requests = CLI-Initiated Requests + Client-Initiated Requests

Where:
  CLI-Initiated Requests = Σ(associate_esl commands) + Σ(associate_multi_esl count parameters)
  Client-Initiated Requests = Σ(handle_client_request: event_type: 4 occurrences)
```

### 0.3 Onboarding Failure Definition

An onboarding attempt is considered **FAILED** if any of the following conditions occur:

1. **Phase I Failures (ME Initiation):**
   - CLI parameter validation error (`Wrong Parameter`, `invalid`, `stopped`)
   - Crypto operation failure (validate_hash, handle_authentication_response_token, generate_onboarding_request_token returns error)
   - AP/ESL validation failure (`add esl error`, ESL not in database, AP offline, ESL already associated)
   - No state transition to "associating"

2. **Phase II Failures (Command Construction):**
   - Database hash not found
   - UUID handle lookup failure
   - Invalid store ID or missing backup key
   - GID/EIID conflict
   - Group object creation failure
   - Command dispatch failure (no "Assoc req to AP" log)

3. **Phase III Failures (Communication):**
   - No Tx data in ME Syslog (TCP/UDS/Agent failure)
   - AP rejection (status != 0)
   - No AP acknowledgement received

4. **Phase V Failures (AP-ESL Execution):**
   - Connection not established (no evtCode=13)
   - Security handshake failure
   - Crypto error (handle_onboarding_response_token returns error)
   - GATT operation failure on specific handle
   - Premature disconnection

5. **Phase VI Failures (Result):**
   - Final error code != 0x00 (e.g., 0x20 timeout)
   - Error code = 0x00 but ESL state did not change to "associated" (state machine issue)

### 0.4 Onboarding Success Definition

An onboarding attempt is considered **SUCCESSFUL** only if:
- Final result: `<ESL Address>: Associated 0x00` (error code = 0x00)
- ESL state changed to "associated"
- All phases (I-VI) completed without errors

### 0.5 Counting Examples

**Example 1: CLI Single ESL**
```
Console Log: associate_esl 00:11:22:33:44:55 12:34:56:78:9A:BC 1 10 5000
Result: 1 onboarding request
```

**Example 2: CLI Multiple ESLs**
```
Console Log: associate_multi_esl 3 00:11:22:33:44:55 12:34:56:78:9A:BC 1 10 5000 ...
Result: 3 onboarding requests (based on count parameter)
```

**Example 3: Client Request**
```
Console Log: handle_client_request: event_type: 4
Result: 1 onboarding request
```

**Example 4: Mixed Sources**
```
Console Log:
  - associate_esl 00:11:22:33:44:55 12:34:56:78:9A:BC 1 10 5000
  - associate_multi_esl 2 00:11:22:33:44:55 AA:BB:CC:DD:EE:FF 1 11 5000 ...
  - handle_client_request: event_type: 4
  - handle_client_request: event_type: 4
  - handle_client_request: event_type: 42  (NOT counted - not event_type 4)
  
Result: 1 + 2 + 1 + 1 = 5 onboarding requests
```

### 0.6 Failure Rate Calculation

```
Onboarding Failure Rate = (Failed Requests / Total Requests) × 100%

Where:
  Failed Requests = Count of requests that meet failure criteria (Section 0.3)
  Total Requests = Count from formula in Section 0.2
```

### 0.7 Log Search Patterns

**To identify all onboarding requests in logs:**

1. Search ME Console Log for:
   - `associate_esl` (count each occurrence as 1)
   - `associate_multi_esl` (extract count parameter for each occurrence)
   - `handle_client_request: event_type: 4` (count each occurrence as 1)

2. Exclude from counting:
   - `handle_client_request: event_type: 40` through `event_type: 49`
   - Any other event_type values

3. For each identified request, track through diagnostic workflow (Sections 2.1-2.8) to determine success/failure

---

## 1. ISSUE OVERVIEW

**Issue Name:** Onboarding QESL failed in ME side [Source: Answer 1]

**Category:** 

**Domain:** IoT/QESL

**Severity:** 

**Impact:** 

**Root Causes (Summary):**
1. **User Configuration Issues:** Wrong token, wrong parameters, invalid store ID, incorrect CLI input [Source: Answer 2, Phase I]
2. **ME Logic Issues:** Crypto failures (validate_hash, handle_authentication_response_token, generate_onboarding_request_token), state machine errors, handle lookup failures [Source: Answer 2, Phase I, Phase II]
3. **Communication Failures:** TCP/UDS failure, Agent failure, AP rejection of parameters (status != 0) [Source: Answer 2, Phase III]
4. **RF/Connection Issues:** Poor RF environment, connection timeout (error 0x20), AP scheduler issues, ESL battery low [Source: Answer 2, Phase V, Phase VI]
5. **Security Failures:** Wrong setup code, key mismatch, authentication failure during security handshake [Source: Answer 2, Phase V]
6. **GATT Operation Failures:** ESL firmware issues (GATT server implementation), incompatible AP-ESL parameters, GATT errors on specific handles [Source: Answer 2, Phase V, Phase VI]
7. **Database/Configuration Conflicts:** Missing UUID handles, database hash not found, ESL address conflicts (gid/eiid inconsistency) [Source: Answer 2, Phase II]

---

## 2. DIAGNOSTIC WORKFLOW

### 2.1 Initial Triage (STEP_INITIAL_TRIAGE)

**Priority:** Critical

**Onboarding Request Counting and Failure Definition:**

All onboarding attempts must be counted and tracked. An onboarding request is defined as:
1. **CLI-initiated requests:** Any request initiated by CLI commands `associate_esl` or `associate_multi_esl`
2. **Client-initiated requests:** Any request initiated by client marked with `handle_client_request: event_type: 4`

**Total Onboarding Count = CLI-initiated requests + Client-initiated requests**

**Onboarding Failure Definition:**
Any onboarding request that does not result in a successful outcome (error code 0x00 AND state changed to "associated") is counted as an onboarding failure. This includes:

1. **ME-rejected requests (Phase I-II failures):**
   - CLI parameter validation failures ("Wrong Parameter", "invalid", "stopped")
   - Address/status validation failures ("add esl error", "no new esl found", "Can't find the esl", "Can't find the AP")
   - Crypto operation failures (validate_hash, handle_authentication_response_token, generate_onboarding_request_token returning errors)
   - Database/handle lookup failures ("ME didn't find database hash", "ME didn't get the corresponding uuid handle")
   - Configuration conflicts (GID/EIID inconsistency, invalid store ID, missing backup keys)
   - State machine errors (no state transition to "associating")

2. **AP-rejected requests (Phase III failures):**
   - AP returns status != 0 in command status event
   - AP rejects parameters sent by ME
   - Communication failures (TCP/UDS failure, Agent failure, no Tx log)

3. **Execution failures (Phase V-VI failures):**
   - Connection failures (error 0x20, timeout, no "link state is connected")
   - Security handshake failures (authentication errors, key mismatch, wrong setup code)
   - GATT operation failures (errors on specific handles, ESL firmware issues)
   - Premature disconnection (link drop before completion)
   - Any non-zero error code in final result ("Associated <errorCode>" where errorCode != 0x00)
   - Success reported but state not changed (error 0x00 but ESL state != "associated")

**Failure Analysis Requirements:**
For each onboarding failure, the following must be analyzed and documented:
- **Failure Phase:** Which phase (I-VI) the failure occurred in
- **Failure Type:** ME rejection, AP rejection, or execution failure
- **Root Cause Category:** User configuration, ME logic, communication, RF/connection, security, GATT operation, or database/configuration
- **Specific Error:** Exact error message, error code, or failure indicator
- **ESL Address:** The specific ESL that failed
- **AP Address:** The associated AP
- **Timestamp:** When the failure occurred
- **Transaction ID:** If available (Phase IV onwards)

**Counting Methodology:**

1. **Identify All Onboarding Attempts:**
   - Search ME Console Log for: `associate_esl` OR `associate_multi_esl` (CLI-initiated)
   - Search ME Console Log for: `handle_client_request: event_type: 4` (client-initiated)
   - Count each occurrence as one onboarding attempt
   - Record ESL address, AP address, and timestamp for each attempt

2. **Identify All Onboarding Failures:**
   - For each onboarding attempt identified above, trace through the diagnostic workflow (Phases I-VI)
   - Mark as failure if ANY of the following conditions are met:
     - Phase I: Any validation error, crypto failure, or no state transition
     - Phase II: Any database/handle error, configuration conflict, or dispatch failure
     - Phase III: No Tx log, AP status != 0, or communication failure
     - Phase IV-V: Connection failure, security failure, GATT failure, or premature disconnection
     - Phase VI: Error code != 0x00 OR (error code = 0x00 but state not changed to "associated")

3. **Calculate Failure Rate:**
   - **Total Onboarding Failures** = Count of all failures identified in step 2
   - **Onboarding Failure Rate** = (Total Onboarding Failures / Total Onboarding Count) × 100%

4. **Categorize Failures by Root Cause:**
   - User Configuration Issues: Count and percentage
   - ME Logic Issues: Count and percentage
   - Communication Failures: Count and percentage
   - RF/Connection Issues: Count and percentage
   - Security Failures: Count and percentage
   - GATT Operation Failures: Count and percentage
   - Database/Configuration Conflicts: Count and percentage

**Priority:** Critical

**Entry Point:** When QESL onboarding failure is reported

**Execute When:**
- Any QESL onboarding failure reported
- Before starting detailed analysis
- To ensure sufficient data for diagnosis

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Syslog | System log file | Timestamps, log level, transaction IDs, event codes |
| ME Console Log | Console output | Timestamps, ESL addresses, error messages, state transitions |

**Analysis Steps:**
1. Verify ME Syslog and Console Log timestamps are aligned or differ by 8 hours [Source: Answer 2, Section 3]
2. Check Log Level: Confirm qesl_me was running with LOG_LEVEL_INFO (4) or higher, ideally LOG_LEVEL_ALL (9) [Source: Answer 2, Section 3]
3. Verify both ME Syslog and ME Console Log are available and complete
4. Check if logs cover the time period of the failure
5. Confirm logs contain sufficient detail for analysis (transaction IDs, error codes, GATT operations)

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Log Level | 4 (LOG_LEVEL_INFO) or 9 (LOG_LEVEL_ALL) | 0-3 (insufficient detail) | Critical |
| Timestamp Alignment | Aligned or 8-hour difference | Other differences | Medium |
| Log Completeness | Both syslog and console available | Missing logs | Critical |

**Decision Logic:**
```
IF Log Level < 4 (LOG_LEVEL_INFO)
  → Root Cause: Insufficient logging enabled
  → Action: Request logs with LOG_LEVEL_INFO (4) or LOG_LEVEL_ALL (9)
  → Temporal Relevance: Cannot proceed without proper logs
  → Criticality: Critical

ELSE IF ME Syslog OR ME Console Log missing
  → Root Cause: Incomplete log data
  → Action: Request both ME Syslog and ME Console Log
  → Temporal Relevance: Cannot proceed without both logs
  → Criticality: Critical

ELSE IF Timestamp alignment unclear
  → Action: Note potential 8-hour offset, proceed with caution
  → Temporal Relevance: May affect event correlation
  → Criticality: Medium

ELSE
  → Logs sufficient for analysis
  → Go to STEP_IDENTIFY_TARGET
  → Temporal Relevance: Proceed immediately
  → Criticality: N/A
```

**Log Level Reference:** [Source: Answer 2, Section 3]
- 0: LOG_LEVEL_NONE
- 1: LOG_LEVEL_ERROR
- 2: LOG_LEVEL_WARNING
- 3: LOG_LEVEL_DEBUG
- 4: LOG_LEVEL_INFO
- 5: LOG_LEVEL_TOKEN
- 9: LOG_LEVEL_ALL


---

### 2.2 Identify Target (STEP_IDENTIFY_TARGET)

**Priority:** Critical

**Execute When:**
- After log integrity verified in STEP_INITIAL_TRIAGE
- Before starting detailed diagnostic analysis
- To identify the specific failing ESL and AP

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | ESL BD_ADDR, AP BD_ADDR, error messages, timestamps |
| ME Syslog | System log file | ESL BD_ADDR, AP BD_ADDR, transaction IDs, timestamps |

**Analysis Steps:**
1. Search ME Console Log for onboarding failure messages [Source: Answer 2, Section 7]
2. Identify the failing ESL BD_ADDR (Bluetooth Device Address)
3. Identify the associated AP BD_ADDR
4. Note the approximate Time of Failure (timestamp)
5. Record any error codes or failure messages associated with the ESL address

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| ESL BD_ADDR identification | Found in logs | Not found | Critical |
| AP BD_ADDR identification | Found in logs | Not found | Critical |
| Failure timestamp | Clear timestamp | Ambiguous or missing | High |

**Decision Logic:**
```
IF ESL BD_ADDR NOT found in logs
  → Root Cause: Insufficient log data or ESL never attempted onboarding
  → Action: Verify ESL was actually attempting onboarding, check log completeness
  → Temporal Relevance: Cannot proceed without target identification
  → Criticality: Critical

ELSE IF AP BD_ADDR NOT found in logs
  → Root Cause: AP information missing from logs
  → Action: Check if AP was online during failure, verify log completeness
  → Temporal Relevance: Cannot proceed without AP identification
  → Criticality: Critical

ELSE IF Failure timestamp unclear
  → Action: Use best available timestamp, proceed with caution
  → Temporal Relevance: May affect event correlation accuracy
  → Criticality: Medium

ELSE
  → Target identified: ESL BD_ADDR, AP BD_ADDR, Timestamp
  → Go to STEP_ME_INITIATION_CHECK
  → Temporal Relevance: Proceed immediately to Phase I analysis
  → Criticality: N/A
```

**Case Study:** [Source: Answer 2, Section 7]
ESL address 12:34:56:78:9A:BC failed onboarding via AP 00:11:22:33:44:55 at timestamp 2024-01-15 10:23:45. This information is used to filter all subsequent log analysis.


---

### 2.3 ME Initiation Check (STEP_ME_INITIATION_CHECK)

**Priority:** High

**Execute When:**
- After target ESL and AP identified in STEP_IDENTIFY_TARGET
- To verify ME logic and local validation before command sent to AP
- Phase I: ME Initiation & Logic Check [Source: Answer 2, Section 8, Phase I]

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | ESL Address, advertising packet reports, CLI commands, validation errors, crypto function results, state transitions |

**Analysis Steps:**
1. **Check Advertising Packet Reception** [Source: Answer 2, Phase I.a]
   - Search ME Console Log for: `<ESL Address>: ... New Esl Device reported`
   - Verify ME received the advertising packet from the ESL

2. **Locate CLI Command Entry** [Source: Answer 2, Phase I.b]
   - Find the onboarding command in console log:
     - `associate_esl <ap-bd-addr> <esl-bd-addr> <egid> <eiid> <advInterval-fastConnTimeout>`
     - `associate_multi_esl <esl count> <ap1-bd-addr> <esl1-bd-addr> <esl1 egid> <esl1 eiid> <esl1 advInterval-fastConnTimeout>...`
   - Check for local validation rejection markers: `Wrong Parameter`, `invalid`, `stopped`, `add esl error`

3. **Validate AP and ESL Addresses** [Source: Answer 2, Phase I.c]
   - ME validates: new device list, ESL database, CAP reception status (QESL only), AP online status, ESL association state
   - Check for error logs:
     - `<ESL Address>: no new esl found`
     - `<ESL Address> can't find the ap addr or esl addr when addNewEsl`
     - `Cant' find esl`
     - `<ESL Address> Can't find the esl, please make sure it is added in database!`
     - `<ESL Address> ESL loadConfig pointer should not be NULL!`
     - `esl <ESL Address> is dormant state, please send wup with AP <AP Address>!`
     - `Cant' find AP <AP Address>`
     - `<ESL Address> ESL Can't find the AP <AP Address>, it is not online or is upgrading FW`
     - `<ESL Address>: esl is already associated/associating AP <AP Address>, stop!`
   - If error found, check ESL status using `list_esl` command output
   
   - **Special Case: Multi-AP Environment with Cross-AP Onboarding Attempt**
     - **Scenario:** System has two APs working, client-initiated onboarding request fails with "can't find esl addr" error
     - **Analysis Steps:**
        1. Search ME Console Log for: `handle_client_request: event_type: 4` (client-initiated onboarding request)
        2. Search ME Console Log for: `<ESL Address>: can't find esl addr` or similar validation error
        3. Search backwards in log for: `<ESL Address>: Associated Success` or `<ESL Address>: Associated 0x00`
        4. Verify the successful onboarding timestamp is BEFORE the failed client request timestamp
        5. Identify which AP completed the successful onboarding (AP1)
        6. Identify which AP the failed client request was targeting (AP2)
        7. Search ME Syslog for:
         `04 [transaction_id] [ESL_address]` (onboarding result from AP1)
         `03 00 00 00 00 [ESL address]` (ADV packet reception from AP2)
        8. Compare ADV reception timestamp with onboarding completion timestamp
        9. Verify ADV was received BEFORE onboarding completed but reported AFTER
        10. **Root Cause Determination:**
          - If ADV from AP2 is received by ME after onboarding success on AP1
          - This indicates: "There is an ADV from another AP received by ME, after onboarding is successful"
          - The ESL is advertising to multiple APs, and ME received advertisement from second AP after first AP completed onboarding
     - **Decision Logic:**
       ```
       IF ESL not found during validation
         AND ESL exists in database with state "associated" to AP1
         AND new onboarding request is for AP2 (AP2 != AP1)
         THEN
           Search Syslog for:
             Pattern 1: "04 [transaction_id] [ESL_address]" (onboarding result from AP1)
             Pattern 2: "03 00 00 00 00 [ESL_address]" (ADV from AP2)
           
           IF Pattern 1 timestamp < Pattern 2 timestamp
            → Root Cause: ME Logic Bug - ADV reporting not filtered by ESL state
            → Explanation: ME should NOT report ADV to client when ESL is in "associated" or "associating" state
            → Explanation: ADV was received before onboarding completed but reported after due to thread scheduling
            → Action: Fix ME logic to filter ADV reporting based on ESL state
            → Action: Before reporting ADV to client, check if ESL state is "associated" or "associating"
            → Action: If ESL is already associated/associating, do NOT report ADV to client
            → Action: This prevents spurious client-initiated onboarding requests for already-associated ESLs
            → Temporal Relevance: ADV received during onboarding but reported after completion
            → Criticality: High
            → Go to STEP_TRIAGE (ME Team)
       ```
     - **Key Metrics:**
       | Metric | Normal | Abnormal | Criticality |
       |--------|--------|----------|-------------|
       | ESL advertising after onboarding | Stopped | Continues to advertise | Medium |
       | Cross-AP ADV reception | Not expected | ADV from AP2 after AP1 success | Medium |
       | ESL association state | Associated to one AP | Multiple onboarding attempts | Medium |

4. **Verify Crypto/Security Generation** [Source: Answer 2, Phase I.d]
   - Check for successful crypto operations:
     - `validate_hash() returned CRYPTO_SUCCESS`
     - `handle_authentication_response_token returned CRYPTO_SUCCESS`
     - `generate_onboarding_request_token() returned CRYPTO_SUCCESS`
   - Any crypto failure indicates ME logic issue or wrong token/nonce

5. **Check State Transition** [Source: Answer 2, Phase I.e]
   - Verify ESL state change:
     - Marker: `<ESL Address>: switch unassociated -> associating`
   - Confirms ME accepted the request and initiated onboarding

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Advertising packet received | "New Esl Device reported" found | Not found | Critical |
| CLI command validation | No "Wrong Parameter" or "invalid" | Validation error present | High |
| Crypto operations | All return CRYPTO_SUCCESS | Any crypto failure | Critical |
| State transition | "switch unassociated -> associating" | No state change or error | Critical |
| AP online status | AP found and online | AP not found or offline | High |
| ESL database status | ESL found in database | ESL not in database | High |

**Decision Logic:**
```
IF handle_authentication_response_token returns error
  → Root Cause: User configuration issue (Wrong token) OR ME logic issue
  → Action: Verify authentication token configuration, check ME crypto implementation
  → Temporal Relevance: Failure occurs during security preparation before AP contact
  → Criticality: Critical

ELSE IF validate_hash returns error
  → Root Cause: ME logic issue (using wrong nonce or advdata) OR ESL issue (wrong nonce or advdata passed)
  → Action: Verify nonce generation logic, check advertising data from ESL
  → Temporal Relevance: Failure occurs during hash validation before onboarding request
  → Criticality: Critical

ELSE IF generate_onboarding_request_token returns error
  → Root Cause: ME logic issue
  → Action: Check ME onboarding request token generation implementation
  → Temporal Relevance: Failure occurs during request token generation
  → Criticality: Critical

ELSE IF "Wrong parameter" OR "invalid" OR "stopped" found
  → Root Cause: User configuration issue, not a bug
  → Action: Correct CLI parameters (ap-bd-addr, esl-bd-addr, egid, eiid, advInterval-fastConnTimeout)
  → Temporal Relevance: Rejected immediately at CLI validation
  → Criticality: High

ELSE IF "add esl error" found AND no crypto error
  → Root Cause: User configuration issue, not a bug
  → Action: Check ESL database status, AP online status, ESL association state
  → Temporal Relevance: Rejected during address/status validation
  → Criticality: High

ELSE IF no errors in Phase I
  → ME initiation logic passed
  → Go to STEP_COMMAND_CONSTRUCTION_CHECK
  → Temporal Relevance: Proceed to Phase II command construction
  → Criticality: N/A
```

**Case Study:** [Source: Answer 2, Phase I]
ESL 12:34:56:78:9A:BC onboarding failed with `handle_authentication_response_token returned CRYPTO_ERROR`. Investigation revealed wrong authentication token configured in ME database. After correcting token, onboarding succeeded.


---

### 2.4 Command Construction Check (STEP_COMMAND_CONSTRUCTION_CHECK)

**Priority:** High

**Execute When:**
- After STEP_ME_INITIATION_CHECK passed (Phase I completed)
- To verify onboarding command construction and parameter preparation
- Phase II: Onboarding Command Construction [Source: Answer 2, Section 8, Phase II]

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | ESL Address, database hash, UUID handles, pairing PIN, Group ID, EIID, error messages |
| ME Syslog | System log file | Command construction logs, transaction IDs |

**Analysis Steps:**
1. **Device Info Retrieval** [Source: Answer 2, Phase II.a]
   - ME searches reportDev list for ESL address
   - Updates device's CAP reception status and GATT hash value
   - Check for validation errors: `Qesl_Status_Index_Error`

2. **AP and Handle Lookup** [Source: Answer 2, Phase II.b]
   - ME finds AP object in eslAps list
   - Retrieves GATT handle list corresponding to device's GATT hash
   - Check for error logs:
     - `ME didn't get the corresponding uuid %s handle!`
     - `ME didn't find database hash %s!`

3. **Backup Material Processing (Optional)** [Source: Answer 2, Phase II.c]
   - If backupMaterialFlag enabled:
     - Validates Store ID
     - Retrieves corresponding key pair
     - Generates random pairing PIN
     - Prepares backup material
   - Check for error logs:
     - `Invalid store ID, please delete esl from db and add again with store id!`
     - `Missing backup key, please using generate_backup_key_pair first!`
   - Check for normal log:
     - `Pairing pin: <pin>`
   - **IMPORTANT:** Pairing PIN for new onboarding flow should be different each time. If same PIN appears, treat onboarding as failed.

4. **Device Initialization Configuration** [Source: Answer 2, Phase II.d]
   - Sets nonce and data pointers based on device type (RevAF or AK)
   - Creates eslInitConfig_t object containing:
     - AP address, EIID, Group ID
     - Database handles, device hash, UUID
     - State

5. **Onboarding Command Construction and Dispatch** [Source: Answer 2, Phase II.e]
   - Checks ESL address conflicts (gid/eiid consistency)
   - Retrieves or creates Group object
   - Obtains Token Claims (Android/OpenSSL only)
   - Builds eslBlob_t with ESL ID/AP address/AP key
   - Allocates socket buffer
   - Sets command ID to QESL_ASSOCIATE_ESL (0x08)
   - Generates incremental transaction ID
   - Constructs onboardingConfig_t with all required parameters
   - Calls grp->addNewEsl() for group-layer processing
   - Fills in QESL CP handle/ECP handle/link key
   - Dispatches command via dispatchApAPICmd()
   - Check for error logs:
     - `<ESL Address>:not allow onboard request, esl gid %d eiid %d is not the same as previous esl gid %d eiid %d`
     - `<ESL Address>: group ptr is null, should not happen !`
   - Check for normal console log:
     - `<ESL Address>: ########## Assoc req to AP:<AP Address>, eid:2, gid:1`

6. **Post-Command Processing** [Source: Answer 2, Phase II.f]
   - Updates device configuration (AP address, GID, EIID, state)
   - Records association start time
   - Updates pairing PIN in database if backup enabled

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| GATT hash found | Database hash found | "ME didn't find database hash" | Critical |
| UUID handle retrieval | All handles found | "ME didn't get the corresponding uuid handle" | Critical |
| Pairing PIN uniqueness | Different PIN each onboarding | Same PIN repeated | High |
| GID/EIID consistency | Consistent with previous | Conflict detected | High |
| Group object creation | Group ptr valid | "group ptr is null" | Critical |
| Command dispatch | "Assoc req to AP" logged | No dispatch log | Critical |

**Decision Logic:**
```
IF "ME didn't find database hash" error found
  → Root Cause: Database/Handle lookup failure - GATT hash missing from database
  → Action: Verify ESL database integrity, ensure GATT hash was properly stored during device discovery
  → Temporal Relevance: Failure occurs during handle lookup before command construction
  → Criticality: Critical

ELSE IF "ME didn't get the corresponding uuid handle" error found
  → Root Cause: Database/Handle lookup failure - UUID handle missing
  → Action: Verify database contains all required GATT handles for the ESL's GATT hash
  → Temporal Relevance: Failure occurs during handle retrieval
  → Criticality: Critical

ELSE IF "Invalid store ID" error found
  → Root Cause: User configuration issue - Invalid store ID in database
  → Action: Delete ESL from database and re-add with correct store ID
  → Temporal Relevance: Failure occurs during backup material processing
  → Criticality: High

ELSE IF "Missing backup key" error found
  → Root Cause: User configuration issue - Backup key pair not generated
  → Action: Use generate_backup_key_pair command to create backup keys
  → Temporal Relevance: Failure occurs during backup material processing
  → Criticality: High

ELSE IF Pairing PIN repeated (same PIN as previous onboarding)
  → Root Cause: ME logic issue - Random PIN generation failure
  → Action: Check ME random number generator, verify PIN generation logic
  → Temporal Relevance: Failure occurs during backup material processing
  → Criticality: High

ELSE IF "not allow onboard request, esl gid/eiid is not the same" error found
  → Root Cause: Configuration conflict - ESL address conflict (gid/eiid inconsistency)
  → Action: Verify GID and EIID parameters match previous configuration for this ESL
  → Temporal Relevance: Failure occurs during command construction
  → Criticality: High

ELSE IF "group ptr is null" error found
  → Root Cause: ME logic issue - Group object creation failure
  → Action: Check ME group management logic, verify group creation for specified GID
  → Temporal Relevance: Failure occurs during command construction
  → Criticality: Critical

ELSE IF "Assoc req to AP" NOT found in console log
  → Root Cause: Command dispatch failure
  → Action: Check ME command dispatch logic, verify socket buffer allocation
  → Temporal Relevance: Failure occurs during command dispatch
  → Criticality: Critical

ELSE IF no errors in Phase II
  → Command construction passed
  → Go to STEP_COMMUNICATION_VERIFICATION
  → Temporal Relevance: Proceed to Phase III communication verification
  → Criticality: N/A
```

**Case Study:** [Source: Answer 2, Phase II]
ESL 12:34:56:78:9A:BC onboarding failed with "ME didn't find database hash 0xABCD1234". Investigation revealed the ESL's GATT services were not properly discovered and stored in database. After re-discovering services and updating database, onboarding succeeded.


---

### 2.5 Communication Verification (STEP_COMMUNICATION_VERIFICATION)

**Priority:** High

**Execute When:**
- After STEP_COMMAND_CONSTRUCTION_CHECK passed (Phase II completed)
- To verify command transmission from ME to AP via Agent
- Phase III: Communication Verification (ME ↔ AP) [Source: Answer 2, Section 8, Phase III]

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Syslog | System log file | Raw data transmission (Tx), Transaction ID, Command ID 0x08, ESL BD_ADDR |
| ME Console Log | Console output | Command status event, cmd id, status code, ESL Address |

**Analysis Steps:**
1. **Verify Command Transmission** [Source: Answer 2, Phase III]
   - Search ME Syslog for raw data transmission log by ESL address
   - Marker: `[Others]eslAp Tx: Data:` followed by `08 [XX XX XX XX] [YY YY YY YY] [ZZ ZZ ZZ ZZ ZZ ZZ]`
     - Where XX = Transaction ID (4 bytes)
     - Where YY = Additional data
     - Where ZZ = ESL BD_ADDR (6 bytes)
   - Confirms command physically left ME and reached Agent/AP

2. **Check AP Acknowledgement** [Source: Answer 2, Phase III]
   - Search ME Console Log for AP acknowledgement
   - Marker: `<ESL Address>: cmd status event recv, cmd id: 8, status:0`
   - Status code interpretation:
     - status: 0 = AP accepted command successfully
     - status != 0 = AP rejected command (refer to error code for reason)

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Tx data present | "[Others]eslAp Tx: Data: 08" found | Tx log missing | Critical |
| Command ID | cmd id: 8 (QESL_ASSOCIATE_ESL) | Wrong command ID | Critical |
| AP status code | status: 0 (accepted) | status != 0 (rejected) | Critical |
| Transaction ID match | TX and RX IDs match | ID mismatch | High |

**Decision Logic:**
```
IF Tx log missing (no "[Others]eslAp Tx: Data: 08" found)
  → Root Cause: Communication failure - TCP/UDS or Agent failure
  → Action: Check TCP connection between qesl_me and qesl_me_agent
  → Action: Check UDS connection between qesl_me_agent and qesl_ap_daemon
  → Action: Verify qesl_me_agent is running and forwarding messages
  → Temporal Relevance: Failure occurs during command transmission from ME to Agent/AP
  → Criticality: Critical
  → Note: Onboarding request rejected by ME or AP counts as onboarding failure (Phase I and Phase II incorporated)

ELSE IF "cmd status event recv" NOT found
  → Root Cause: Communication failure - AP did not acknowledge command
  → Action: Check AP daemon status, verify AP is online and responsive
  → Action: Check network connectivity between Agent and AP daemon
  → Temporal Relevance: Failure occurs during AP acknowledgement
  → Criticality: Critical

ELSE IF status != 0 (AP rejected command)
  → Root Cause: AP rejection - AP does not accept parameters sent to it
  → Action: Refer to error code for exact reason
  → Action: Verify command parameters match AP expectations
  → Action: Check AP logs for detailed rejection reason
  → Temporal Relevance: AP rejected command immediately upon receipt
  → Criticality: Critical
  → Note: Onboarding request rejected by AP counts as onboarding failure

ELSE IF status: 0 (AP accepted command)
  → Communication verification passed
  → ME successfully handed off task to AP
  → Issue is likely downstream (AP-ESL execution)
  → Go to STEP_TRANSACTION_CORRELATION
  → Temporal Relevance: Proceed to Phase IV transaction tracking
  → Criticality: N/A
```

**Case Study:** [Source: Answer 2, Phase III]
ESL 12:34:56:78:9A:BC onboarding failed with no Tx log found in ME Syslog. Investigation revealed qesl_me_agent process had crashed, preventing message forwarding. After restarting qesl_me_agent, onboarding succeeded.

**Note:** [Source: Answer 2, Phase III]
Onboarding request rejected by either AP or ME (in Phase I or Phase II) is counted as an onboarding failure. This step verifies the command successfully reached the AP and was accepted for execution.


---

### 2.6 Transaction Correlation (STEP_TRANSACTION_CORRELATION)

**Priority:** Medium

**Execute When:**
- After STEP_COMMUNICATION_VERIFICATION passed (status: 0 received)
- To track the specific transaction through ME logs
- Phase IV: Transaction Correlation (Syslog Analysis) [Source: Answer 2, Section 8, Phase IV]

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Syslog | System log file | Transaction ID, Command ID, Event Code, timestamps |

**Analysis Steps:**
1. **Locate Associate Request (Cmd 0x08)** [Source: Answer 2, Phase IV]
   - Search ME Syslog around the timestamp from Phase I (CLI command entry)
   - Marker: `send transaction_id = [X], cmd id = 8`
   - Record the Transaction ID [X] for correlation

2. **Locate Corresponding Associate Result (Evt 0x04)** [Source: Answer 2, Phase IV]
   - Search ME Syslog for the matching transaction ID
   - Marker: `recv transaction_id = [X], evtCode= 4`
   - This event contains the final onboarding result from AP

3. **Verify Transaction ID Consistency** [Source: Answer 2, Phase IV]
   - All intermediate events (Connect, GATT operations) must match this Transaction ID [X]
   - Ensures all logged events belong to the same onboarding attempt

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Transaction ID found | "send transaction_id = [X]" found | Transaction ID not found | High |
| Result event received | "recv transaction_id = [X], evtCode= 4" found | Result event missing | High |
| Transaction ID consistency | All events have same transaction ID | ID mismatch in events | Medium |
| Time between send and recv | < 30 seconds typical | > 60 seconds | Medium |

**Decision Logic:**
```
IF "send transaction_id" NOT found in ME Syslog
  → Root Cause: Logging issue or command not actually sent
  → Action: Verify log completeness, check if command was dispatched in Phase II
  → Temporal Relevance: Cannot track transaction without ID
  → Criticality: High

ELSE IF "recv transaction_id, evtCode= 4" NOT found
  → Root Cause: AP never sent final result OR result lost in communication
  → Action: Check AP logs for result transmission
  → Action: Verify Agent forwarding of result event
  → Action: Check if AP is still processing (timeout scenario)
  → Temporal Relevance: Result expected within 30 seconds of command send
  → Criticality: High

ELSE IF Transaction ID mismatch in intermediate events
  → Root Cause: Logging issue or concurrent onboarding attempts
  → Action: Filter events carefully by transaction ID
  → Action: Check for concurrent onboarding of multiple ESLs
  → Temporal Relevance: May cause confusion in event correlation
  → Criticality: Medium

ELSE IF Transaction ID found and result received
  → Transaction correlation successful
  → Keep Transaction ID [X] for Phase V analysis
  → All intermediate events (Connect, GATT) must match this ID
  → Go to STEP_AP_ESL_EXECUTION_ANALYSIS
  → Temporal Relevance: Proceed to Phase V AP-ESL execution analysis
  → Criticality: N/A
```

**Case Study:** [Source: Answer 2, Phase IV]
ESL 12:34:56:78:9A:BC onboarding: Transaction ID 0x00001234 found in "send transaction_id = 4660, cmd id = 8". Corresponding result found in "recv transaction_id = 4660, evtCode= 4" 15 seconds later. All intermediate GATT events matched transaction ID 4660, confirming proper correlation.

**Note:** [Source: Answer 2, Phase IV]
The Transaction ID is critical for filtering logs when multiple ESLs are onboarding concurrently. All subsequent analysis in Phase V must use this Transaction ID to isolate events for the specific failing ESL.


---

### 2.7 AP-ESL Execution Analysis (STEP_AP_ESL_EXECUTION_ANALYSIS)

**Priority:** Critical

**Execute When:**
- After STEP_TRANSACTION_CORRELATION completed (Transaction ID identified)
- To analyze the 13 sub-procedures of AP-ESL onboarding execution
- Phase V: AP-ESL Execution Analysis [Source: Answer 2, Section 8, Phase V]

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | Link state, GATT indications, crypto results, error messages, ESL Address |
| ME Syslog | System log file | evtCode (13=connect, 11=GATT indication), Transaction ID, timestamps |

**Analysis Steps:**

**Step 1: Link Establishment** [Source: Answer 2, Phase V, Step 1]
- Check if AP reported connection
- ME Console Log marker: `The link state is connected(legacy mode)`
- ME Syslog marker: `evtCode=13` (connection event)
- Verify connection established between AP and ESL

**Step 2-3: Security Handshake** [Source: Answer 2, Phase V, Step 2-3]
- Check for security keys exchange
- Look for errors immediately following connection
- Verify encryption and authentication completed

**Step 4-12: GATT Operations (Read/Write)** [Source: Answer 2, Phase V, Step 4-12]
- Scan for GATT Indication events in Console or `evtCode=11` in Syslog
- **Sub-check a: Encryption Key Verification**
  - Marker: `handle_onboarding_response_token() returned CRYPTO_SUCCESS`
  - Confirms onboarding response token successfully decrypted using encryption key
- **Sub-check b: GATT Handle Progression**
  - Check if flow stopped at a specific GATT handle
  - Examples:
    - Stopped after `GATT_Write_Request(Absolute Time)`?
    - Stopped at `GATT_Read_Request(FW Version)`?
  - Identify which GATT characteristic caused failure

**Step 13: Disconnection** [Source: Answer 2, Phase V, Step 13]
- Check if link dropped unexpectedly before flow finished
- Verify disconnection occurred after all GATT operations completed
- Look for premature disconnection errors

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Connection established | "link state is connected" OR evtCode=13 | No connection event | Critical |
| Security handshake | No errors after connection | Security errors | Critical |
| Encryption key verification | "handle_onboarding_response_token() returned CRYPTO_SUCCESS" | CRYPTO_ERROR | Critical |
| GATT operations completion | All GATT read/write successful | Stopped at specific handle | High |
| Disconnection timing | After all GATT ops complete | Premature disconnection | High |

**Decision Logic:**
```
IF Connection NOT established (no "link state is connected" OR no evtCode=13)
  → Root Cause: RF/Connection issue - Link establishment failure
  → Action: Check RF environment, ESL battery level, AP scheduler
  → Action: Verify ESL is in range and advertising
  → Temporal Relevance: Failure occurs during Step 1 (link establishment)
  → Criticality: Critical
  → Go to STEP_RESULT_INTERPRETATION for error code analysis

ELSE IF Security handshake errors found (Step 2-3)
  → Root Cause: Security failure - Key exchange or authentication failure
  → Action: Verify setup code, check key mismatch
  → Action: Review security configuration on both AP and ESL
  → Temporal Relevance: Failure occurs during Step 2-3 (security handshake)
  → Criticality: Critical
  → Go to STEP_RESULT_INTERPRETATION for error code analysis

ELSE IF handle_onboarding_response_token() returned CRYPTO_ERROR
  → Root Cause: Security failure - Onboarding response token decryption failure
  → Action: Verify encryption key, check token format
  → Action: Review crypto implementation on ME side
  → Temporal Relevance: Failure occurs during Step 4-12 (GATT operations, encryption key check)
  → Criticality: Critical
  → Go to STEP_RESULT_INTERPRETATION for error code analysis

ELSE IF GATT operation stopped at specific handle
  → Root Cause: GATT operation failure - ESL firmware issue or incompatible parameters
  → Action: Identify the failing GATT handle and characteristic
  → Action: Check ESL firmware GATT server implementation for that characteristic
  → Action: Verify AP-ESL parameter compatibility for that characteristic
  → Temporal Relevance: Failure occurs during Step 4-12 (specific GATT operation)
  → Criticality: High
  → Go to STEP_RESULT_INTERPRETATION for error code analysis

ELSE IF Premature disconnection (before GATT ops complete)
  → Root Cause: Link drop - Unexpected disconnection
  → Action: Check RF stability, ESL battery, interference
  → Action: Review disconnection reason code
  → Temporal Relevance: Failure occurs during Step 4-12 or Step 13 (disconnection)
  → Criticality: High
  → Go to STEP_RESULT_INTERPRETATION for error code analysis

ELSE IF All 13 steps completed successfully
  → AP-ESL execution completed
  → Go to STEP_RESULT_INTERPRETATION for final result analysis
  → Temporal Relevance: Proceed to Phase VI result interpretation
  → Criticality: N/A
```

**Case Study:** [Source: Answer 2, Phase V]
ESL 12:34:56:78:9A:BC onboarding: Connection established (evtCode=13), security handshake passed, but GATT operations stopped at "GATT_Write_Request(Absolute Time)" with error. Investigation revealed ESL firmware had bug in Absolute Time characteristic write handler. After ESL firmware update, onboarding succeeded.

**13 Sub-Procedures Summary:** [Source: Answer 2, Phase V]
1. Link Establishment
2-3. Security Handshake (key exchange, authentication)
4-12. GATT Operations (read/write characteristics: QESL CP, Absolute Time, CCCD, FW Version, etc.)
13. Disconnection


---

### 2.8 Result Interpretation (STEP_RESULT_INTERPRETATION)

**Priority:** Critical

**Execute When:**
- After STEP_AP_ESL_EXECUTION_ANALYSIS completed (or failed)
- To interpret final error codes and synthesize findings
- Phase VI: Result Interpretation & Conclusion [Source: Answer 2, Section 8, Phase VI]

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | Associated <errorCode>, GATT result <errorCode>, opcode, handle, ESL Address |

**Analysis Steps:**
1. **Locate Final Result in ME Console** [Source: Answer 2, Phase VI]
   - Marker: `<ESL Address>: Associated <errorCode>`
   - This is the final onboarding result reported by AP to ME

2. **Check GATT Operation Results** [Source: Answer 2, Phase VI]
   - Marker: `GATT result <errorCode>, opcode: <OPCODE>, handle:<HANDLE>`
   - Identifies specific GATT operation that failed (if applicable)

3. **Synthesize Findings** [Source: Answer 2, Phase VI]
   - Combine error code with findings from Phase I-V
   - Map to one of four scenarios (A-D) below

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Final error code | 0x00 (success) | Non-zero error code | Critical |
| GATT operation result | All GATT ops successful | GATT error on specific handle | High |
| State change after success | State changed to associated | State unchanged despite 0x00 | High |

**Decision Logic - Four Scenarios:**

**Scenario A: Error 0x20/Timeout during Connection** [Source: Answer 2, Phase VI, Scenario A]
```
IF errorCode = 0x20 (Timeout) AND failure during connection (Step 1)
  → Root Cause: RF Environment / AP Scheduler / ESL Battery
  → Action: Check RF signal strength and interference
  → Action: Verify ESL battery level (low battery causes connection failures)
  → Action: Check AP scheduler load (overloaded AP may timeout connections)
  → Action: Verify ESL is in range and advertising properly
  → Temporal Relevance: Timeout occurs during link establishment (Step 1)
  → Criticality: Critical
  → Go to STEP_TRIAGE (RF Team or AP Team)
```

**Scenario B: Security Fail during Sub-procedure 2/3** [Source: Answer 2, Phase VI, Scenario B]
```
IF Security error during Step 2-3 (security handshake)
  → Root Cause: Wrong Setup Code / Key Mismatch
  → Action: Verify setup code configuration on ME and ESL
  → Action: Check authentication token and key pair
  → Action: Verify security keys match between AP and ESL
  → Action: Review crypto configuration on both sides
  → Temporal Relevance: Failure occurs during security handshake (Step 2-3)
  → Criticality: Critical
  → Go to STEP_TRIAGE (ME Team or ESL Firmware Team)
```

**Scenario C: GATT Error on specific handle** [Source: Answer 2, Phase VI, Scenario C]
```
IF GATT error on specific handle during Step 4-12
  → Root Cause: ESL Firmware (GATT Server implementation) OR incompatible AP-ESL params
  → Action: Identify the failing GATT handle and characteristic from "GATT result <errorCode>, opcode: <OPCODE>, handle:<HANDLE>"
  → Action: Check ESL firmware GATT server implementation for that characteristic
  → Action: Verify characteristic supports the requested operation (read/write/indicate)
  → Action: Check if AP-ESL parameters are compatible for that characteristic
  → Action: Review GATT error code for specific failure reason
  → Temporal Relevance: Failure occurs during specific GATT operation (Step 4-12)
  → Criticality: High
  → Go to STEP_TRIAGE (ESL Firmware Team or AP Team)
```

**Scenario D: ME received success (0x00) but State didn't change** [Source: Answer 2, Phase VI, Scenario D]
```
IF errorCode = 0x00 (success) BUT ESL state did NOT change to "associated"
  → Root Cause: ME State Machine Logic issue
  → Action: Check ME state machine implementation
  → Action: Verify state transition logic after successful onboarding
  → Action: Check if state update was blocked by another condition
  → Action: Review ME logs for state machine errors
  → Temporal Relevance: Failure occurs after AP reports success (post-Step 13)
  → Criticality: High
  → Go to STEP_TRIAGE (ME Team)
```

**Error Code Reference:** [Source: Answer 2, Phase VI]
| Error Code | Meaning | Typical Cause |
|------------|---------|---------------|
| 0x00 | Success | Onboarding completed successfully |
| 0x20 | Timeout | Connection timeout, RF issues, ESL battery low, AP scheduler overload |
| Other codes | Various failures | Refer to QESL error code documentation for specific meanings |

**Case Study:** [Source: Answer 2, Phase VI]
ESL 12:34:56:78:9A:BC onboarding failed with "Associated 0x20" (timeout). Analysis showed ESL battery voltage was 2.1V (critically low). After replacing ESL battery, onboarding succeeded with "Associated 0x00".


---

### 2.9 ADV Packet After Successful Onboarding (Including Cold_Reset Scenario)

**Priority:** High

**Execute When:**
- After STEP_RESULT_INTERPRETATION when errorCode = 0x00 AND state changed to "associated"
- BUT within a few seconds, ESL receives ADV packet and ME sets tag status to "unassociated"
- This scenario should be considered an onboarding failure

**Important Note on Cold_Reset Display:**
Even if the log displays "ESL deasso due to Cold_Reset_By_Software_Command", this is still fundamentally caused by ME receiving an ADV packet and parsing the Cold_Reset flag from the ADV data. This belongs to the same category as section 2.9 (ADV packet received after successful onboarding). The Cold_Reset indication can be ignored as it's merely a symptom of the underlying ADV reception issue, not a separate root cause.

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | Associated Success, New Esl Device reported, ADV packet logs, ESL Address, AP Address, timestamps |
| ME Syslog | System log file | ADV packet reception (03 00 00 00 00), timestamps |

**Analysis Steps:**

1. Search ME Console Log for: `<ESL Address>: Associated Success` (onboarding success)
2. Record the timestamp of successful onboarding
3. Search ME Console Log for: `<ESL Address>: ... New Esl Device` or ADV packet logs
4. Check if ADV packet timestamp is within 5 seconds after onboarding success
5. Identify which AP reported the ADV packet
6. Compare reporting AP with onboarding AP address
7. If same AP → Sub-Scenario E1 (sync failure)
8. If different AP → Sub-Scenario E2 (ME threading issue)
9. Search ME Syslog for: `03 00 00 00 00 [ESL address]` (ADV packet reception)
10. Verify actual ADV reception time vs reporting time

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| ADV after onboarding | No ADV received | ADV received within 5 seconds | High |
| ESL state persistence | Remains "associated" | Changes to "unassociated" | High |
| AP source consistency | N/A | Same AP or different AP | High |

**Decision Logic - Two Sub-Scenarios:**

**Sub-Scenario 1: ADV from Same AP**
```
IF ADV packet is reported by the same AP that completed onboarding
  → Root Cause: ESL and AP did not truly synchronize
  → Explanation: Despite successful onboarding completion, ESL continues advertising
  → This indicates the ESL did not properly establish sync with the AP
  → Action: Check ESL firmware sync logic after onboarding
  → Action: Verify ESL stops advertising after successful association
  → Action: Check AP sync establishment confirmation
  → Action: Review ESL state machine - verify transition from "associating" to "associated"
  → Action: Check if ESL received and processed all GATT writes correctly
  → Temporal Relevance: ADV received within seconds after onboarding success
  → Criticality: High
  → Go to STEP_TRIAGE (ESL Firmware Team + AP Team)
```

**Sub-Scenario 2: ADV from Different AP**
```
IF ADV packet is reported by a different AP (not the one that completed onboarding)
  → Root Cause: ME multi-threading resource competition causing delayed ADV reporting
  → Explanation: ADV was received earlier but delayed in ME processing queue
  
  → Note: Even if log shows "ESL deasso due to Cold_Reset_By_Software_Command", the root cause is still that ME received ADV and parsed the Cold_Reset flag from it. The Cold_Reset is a consequence, not the cause.
  → The ADV may have been received before/during onboarding but reported after success
  → Action: Check ME thread synchronization and message queue handling
  → Action: Review ME advertising packet processing timestamps
  → Action: Verify ME thread priority and resource allocation
  → Action: Check if ME advertising handler thread is blocked or delayed
  → Action: Compare ADV reception timestamp vs onboarding completion timestamp
  → Action: Review ME multi-threading architecture for race conditions
  
  → Important: If client attempts to re-onboard the ESL (that reported ADV) to the different AP:
    - The re-onboarding attempt will fail with Connection_LE_Create_Connection_Timeout
    - Root Cause: AP1 and ESL have already synchronized successfully
    - The ESL is already in sync with AP1 and will not respond to connection attempts from AP2
    - This is expected behavior - ESL can only be synced with one AP at a time
    - Action: Do not count this subsequent connection timeout as a separate onboarding failure
    - Action: This is a consequence of the delayed ADV reporting, not an independent failure
  
  → Temporal Relevance: ADV reported after onboarding but may have been received earlier
  → Criticality: High
  → Go to STEP_TRIAGE (ME Team)
```

**Case Study:**
ESL 12:34:56:78:9A:BC successfully onboarded to AP 00:11:22:33:44:55 with "Associated 0x00" and state changed to "associated". However, 3 seconds later, ME Console Log showed "New Esl Device reported" from the same AP. Investigation revealed ESL firmware did not properly stop advertising after onboarding completion. After ESL firmware update to fix advertising stop logic, the issue was resolved.

---

### 2.10 Keep-Alive Mechanism Timeout During Onboarding

**Priority:** High

**Execute When:**
- When ME discovers "unknown reason for deAssociate"
- When ESL status switches from "associating" to "unassociated" unexpectedly
- When onboarding takes longer than 2 minutes

**Background:**
When ME sends an onboarding command to an ESL, the ESL's status is modified from "unassociated" to "associating". During this time, ME tracks the ESL using a keep-alive mechanism that sends ASP (Advertising Synchronization Packet) with opcode 0 every 2 minutes to monitor ESL responsiveness.

**Root Cause:**
ME logic bug - ME incorrectly processes keep-alive timeout even when ESL is in "associating" state. When onboarding requires connection establishment and pairing operations that take more than 2 minutes (which is normal when onboarding many ESLs), the keep-alive timeout expires. ME then automatically switches the ESL's status from "associating" to "unassociated", even though the onboarding process is still legitimately in progress on the AP side.

**Expected Behavior:**
ME should ignore keep-alive timeout when ESL is in "associating" state, as connection establishment taking more than 2 minutes is normal behavior when onboarding multiple ESLs.

**Actual Behavior:**
ME incorrectly handles keep-alive timeout during "associating" state, causing premature deassociation.

**Data Sources:**
| Source | Log Type | Key Fields |
|--------|----------|------------|
| ME Console Log | Console output | ESL Address, state transitions, "unknown reason for deAssociate", timestamps |
| ME Syslog | System log file | ASP transmission logs (opcode 0), timestamps, transaction IDs |

**Analysis Steps:**

1. Search ME Console Log for: `<ESL Address>: unknown reason for deAssociate`
2. Search ME Console Log for: `<ESL Address>: switch associating -> unassociated`
3. Calculate time elapsed since onboarding command was sent
4. Check if time elapsed > 2 minutes (120 seconds)
5. Verify if onboarding result was reported after the state change to "unassociated"
6. Confirm ESL was in "associating" state when timeout occurred

**Key Metrics/Thresholds:**
| Metric | Normal | Abnormal | Criticality |
|--------|--------|----------|-------------|
| Onboarding duration | < 120 seconds typical | > 120 seconds (normal for many ESLs) | N/A |
| Keep-alive timeout | 120 seconds (2 minutes) | N/A | N/A |
| ESL state at timeout | "associating" | Should be ignored | High |

**Decision Logic:**
```
IF "unknown reason for deAssociate" OR "switch associating -> unassociated" found
  AND time_elapsed_since_onboarding_start > 120 seconds
  AND ESL was in "associating" state when timeout occurred
  THEN
    → Root Cause: ME Logic Bug - Keep-alive timeout incorrectly processed during "associating" state
    → Explanation: ME should ignore keep-alive timeout when ESL is in "associating" state
    → Explanation: Connection establishment > 2 minutes is normal when onboarding many ESLs
    → Action: Fix ME logic to ignore keep-alive timeout when ESL state is "associating"
    → Action: Keep-alive timeout should only apply to ESLs in "associated" state (for monitoring sync loss)
    → Action: During onboarding ("associating" state), rely on AP's onboarding result event instead
    → Temporal Relevance: Timeout occurs at 2-minute mark during onboarding
    → Criticality: High
    → Go to STEP_TRIAGE (ME Team)
```

**Case Study:**
When onboarding 10 ESLs, ESL 12:34:56:78:9A:BC started onboarding at 10:00:00. At 10:02:15, ME logged "unknown reason for deAssociate" and switched status from "associating" to "unassociated" due to keep-alive timeout. However, the onboarding was still legitimately in progress on AP side. The onboarding result (Associated 0x00) was reported at 10:02:45, but ME had already given up. Investigation revealed this is an ME logic bug - ME should not process keep-alive timeout when ESL is in "associating" state, as connection establishment taking > 2 minutes is expected behavior when onboarding multiple ESLs.

**Fix Recommendation:**
Modify ME keep-alive timeout handler to check ESL state before processing timeout

### 2.11 Triage to Other Teams (STEP_TRIAGE)

**Priority:** High

**Triage Decision Matrix:**

| Team | When to Triage | Required Info | Priority | Criticality |
|------|----------------|---------------|----------|-------------|
| ME Team | Crypto failures (validate_hash, handle_authentication_response_token, generate_onboarding_request_token), ME state machine issues, handle lookup failures, group object creation failures | ME Console Log, ME Syslog, crypto error logs, state transition logs | High | Critical |
| AP Team | AP rejection (status != 0), AP scheduler issues, connection timeout (0x20), command dispatch failures, incompatible AP-ESL parameters | ME Console Log, ME Syslog, AP logs, command status events, error code 0x20 | High | Critical |
| ESL Firmware Team | GATT server implementation issues, GATT operation failures on specific handles, security handshake failures (ESL side), wrong nonce/advdata from ESL | ME Console Log, GATT result logs with handle/opcode, ESL firmware version, GATT error codes | High | High |
| RF Team | RF environment issues, poor signal strength, interference, ESL out of range | ME Console Log, connection timeout logs (0x20), RF measurements, ESL location | Medium | High |
| Network Team | TCP/UDS communication failures, Agent failures, message forwarding issues | ME Syslog, Agent logs, TCP/UDS connection status, Tx/Rx logs | High | Critical |
| User Support | User configuration issues (wrong token, wrong parameters, invalid store ID, missing backup keys) | ME Console Log, CLI command logs, validation error messages, user configuration | Medium | Medium |

**Decision Logic:**
```
IF Crypto failure (validate_hash, handle_authentication_response_token, generate_onboarding_request_token)
  → Triage to ME Team with ME Console Log + crypto error details
  → Temporal Relevance: Escalate immediately upon crypto failure detection
  → Criticality: Critical

ELSE IF ME state machine issue (success 0x00 but state unchanged)
  → Triage to ME Team with ME Console Log + state transition logs
  → Temporal Relevance: Escalate after confirming state machine logic issue
  → Criticality: High

ELSE IF Database/Handle lookup failure
  → Triage to ME Team with ME Console Log + database hash + UUID handle errors
  → Temporal Relevance: Escalate after confirming database integrity issue
  → Criticality: Critical

ELSE IF AP rejection (status != 0) OR AP scheduler issue
  → Triage to AP Team with ME Console Log + ME Syslog + command status event + error code
  → Temporal Relevance: Escalate immediately upon AP rejection
  → Criticality: Critical

ELSE IF Connection timeout (0x20)
  → Triage to RF Team AND AP Team with ME Console Log + connection logs + RF measurements
  → Temporal Relevance: Escalate after confirming timeout during connection
  → Criticality: Critical (if persistent), High (if intermittent)

ELSE IF GATT operation failure on specific handle
  → Triage to ESL Firmware Team with ME Console Log + GATT result logs (handle, opcode, error code)
  → Temporal Relevance: Escalate after identifying failing GATT characteristic
  → Criticality: High

ELSE IF Security handshake failure (Step 2-3)
  → Triage to ME Team AND ESL Firmware Team with ME Console Log + security error logs
  → Temporal Relevance: Escalate after confirming security failure
  → Criticality: Critical

ELSE IF TCP/UDS communication failure (Tx missing)
  → Triage to Network Team with ME Syslog + Agent logs + TCP/UDS status
  → Temporal Relevance: Escalate immediately upon communication failure detection
  → Criticality: Critical

ELSE IF User configuration issue (wrong parameters, invalid store ID, missing backup keys)
  → Triage to User Support with ME Console Log + CLI command logs + validation errors
  → Temporal Relevance: Escalate after confirming user configuration error
  → Criticality: Medium

ELSE
  → Continue analysis or escalate to engineering for further investigation
  → Temporal Relevance: After completing all diagnostic steps
  → Criticality: Medium
```


---

## 3. DECISION TREES

### 3.1 Overall Triage Flow

```mermaid
graph TD
    A[Start: QESL Onboarding Failure Reported] --> B[STEP_INITIAL_TRIAGE: Check Log Integrity]
    B -->|Logs Insufficient| C[Request Proper Logs: LOG_LEVEL_INFO or LOG_LEVEL_ALL]
    B -->|Logs Sufficient| D[STEP_IDENTIFY_TARGET: Find ESL/AP Address]
    
    D -->|Target Not Found| E[Verify ESL Attempted Onboarding]
    D -->|Target Found| F[STEP_ME_INITIATION_CHECK: Phase I]
    
    F -->|Crypto Failure| G[Root Cause: User Config or ME Logic Issue]
    F -->|Validation Error| H[Root Cause: User Configuration Issue]
    F -->|Phase I Passed| I[STEP_COMMAND_CONSTRUCTION_CHECK: Phase II]
    
    I -->|Database/Handle Error| J[Root Cause: Database Integrity Issue]
    I -->|Config Conflict| K[Root Cause: GID/EIID Conflict]
    I -->|Phase II Passed| L[STEP_COMMUNICATION_VERIFICATION: Phase III]
    
    L -->|Tx Missing| M[Root Cause: TCP/UDS or Agent Failure]
    L -->|AP Rejected| N[Root Cause: AP Rejection]
    L -->|Status: 0| O[STEP_TRANSACTION_CORRELATION: Phase IV]
    
    O -->|Transaction ID Found| P[STEP_AP_ESL_EXECUTION_ANALYSIS: Phase V]
    
    P -->|Connection Failed| Q[STEP_RESULT_INTERPRETATION: Scenario A]
    P -->|Security Failed| R[STEP_RESULT_INTERPRETATION: Scenario B]
    P -->|GATT Failed| S[STEP_RESULT_INTERPRETATION: Scenario C]
    P -->|Success but State Unchanged| T[STEP_RESULT_INTERPRETATION: Scenario D]
    
    Q --> U[STEP_TRIAGE: RF Team or AP Team]
    R --> V[STEP_TRIAGE: ME Team or ESL Firmware Team]
    S --> W[STEP_TRIAGE: ESL Firmware Team or AP Team]
    T --> X[STEP_TRIAGE: ME Team]
    
    G --> Y[STEP_TRIAGE: ME Team or User Support]
    H --> Z[STEP_TRIAGE: User Support]
    J --> AA[STEP_TRIAGE: ME Team]
    K --> AB[STEP_TRIAGE: User Support]
    M --> AC[STEP_TRIAGE: Network Team]
    N --> AD[STEP_TRIAGE: AP Team]
```

**Node Descriptions:**
| Node | Action | Criticality |
|------|--------|-------------|
| A | Entry point when onboarding failure reported | N/A |
| B | Verify log integrity and log level | Critical |
| D | Identify failing ESL and AP addresses | Critical |
| F | Check ME initiation logic (Phase I) | High |
| I | Check command construction (Phase II) | High |
| L | Verify communication ME to AP (Phase III) | High |
| O | Track transaction ID (Phase IV) | Medium |
| P | Analyze AP-ESL execution (Phase V) | Critical |
| Q-T | Interpret results (Phase VI, Scenarios A-D) | Critical |
| U-AD | Triage to appropriate teams | High |

---

### 3.2 Specific Analysis Path - Phase I to Phase VI

```mermaid
graph TD
    A[Phase I: ME Initiation Check] --> B{Advertising Packet Received?}
    B -->|No| C[Root Cause: ESL Not Advertising]
    B -->|Yes| D{CLI Command Valid?}
    
    D -->|No| E[Root Cause: User Config Issue]
    D -->|Yes| F{AP/ESL Validation Passed?}
    
    F -->|No| G[Root Cause: Database/Status Issue]
    F -->|Yes| H{Crypto Operations Success?}
    
    H -->|No| I[Root Cause: Crypto Failure]
    H -->|Yes| J{State Transition OK?}
    
    J -->|No| K[Root Cause: ME State Machine Issue]
    J -->|Yes| L[Phase II: Command Construction]
    
    L --> M{Database Hash Found?}
    M -->|No| N[Root Cause: Database Integrity Issue]
    M -->|Yes| O{UUID Handles Found?}
    
    O -->|No| P[Root Cause: Handle Lookup Failure]
    O -->|Yes| Q{Command Dispatched?}
    
    Q -->|No| R[Root Cause: Dispatch Failure]
    Q -->|Yes| S[Phase III: Communication Verification]
    
    S --> T{Tx Data Present?}
    T -->|No| U[Root Cause: TCP/UDS Failure]
    T -->|Yes| V{AP Status: 0?}
    
    V -->|No| W[Root Cause: AP Rejection]
    V -->|Yes| X[Phase IV: Transaction Correlation]
    
    X --> Y[Phase V: AP-ESL Execution]
    
    Y --> Z{Connection Established?}
    Z -->|No| AA[Scenario A: Timeout/RF Issue]
    Z -->|Yes| AB{Security Handshake OK?}
    
    AB -->|No| AC[Scenario B: Security Failure]
    AB -->|Yes| AD{GATT Operations OK?}
    
    AD -->|No| AE[Scenario C: GATT Failure]
    AD -->|Yes| AF{Disconnection OK?}
    
    AF -->|No| AG[Scenario C: Premature Disconnect]
    AF -->|Yes| AH[Phase VI: Result Interpretation]
    
    AH --> AI{Error Code?}
    AI -->|0x00| AJ{State Changed?}
    AI -->|0x20| AA
    AI -->|Other| AK[Check Error Code Meaning]
    
    AJ -->|No| AL[Scenario D: State Machine Issue]
    AJ -->|Yes| AM[Onboarding Success]
```

---

## 4. QUICK REFERENCE

### Key Thresholds
| Metric | Normal Range [Criticality] | Warning [Criticality] | Critical [Criticality] |
|--------|----------------------------|----------------------|------------------------|
| Log Level | 4 (LOG_LEVEL_INFO) or 9 (LOG_LEVEL_ALL) [Low] | 3 (LOG_LEVEL_DEBUG) [Medium] | 0-2 (insufficient detail) [Critical] |
| Connection Timeout | < 10 seconds [Low] | 10-30 seconds [Medium] | > 30 seconds or error 0x20 [Critical] |
| Transaction Correlation Time | < 30 seconds [Low] | 30-60 seconds [Medium] | > 60 seconds [High] |
| Error Code | 0x00 (success) [Low] | N/A | 0x20 (timeout) or other non-zero [Critical] |
| GATT Operations | All successful [Low] | 1-2 retries [Medium] | Failure on specific handle [High] |

### Common Patterns
1. **Crypto Failure + Wrong Token:** validate_hash or handle_authentication_response_token returns error → Check authentication token configuration [Criticality: Critical]
2. **Connection Timeout (0x20) + Low Battery:** Error 0x20 during connection → Check ESL battery level (< 2.5V critical) [Criticality: Critical]
3. **GATT Failure on Specific Handle:** GATT operation stops at specific characteristic → ESL firmware GATT server bug [Criticality: High]
4. **Tx Missing + Agent Down:** No Tx log in ME Syslog → qesl_me_agent process crashed or TCP/UDS failure [Criticality: Critical]
5. **Success (0x00) but State Unchanged:** Error code 0x00 but ESL state not "associated" → ME state machine logic issue [Criticality: High]
6. **Database Hash Not Found:** "ME didn't find database hash" → ESL GATT services not properly discovered [Criticality: Critical]
7. **AP Rejection (status != 0):** AP returns non-zero status → Check AP logs for rejection reason [Criticality: Critical]

### Triage Quick Guide
- **Crypto failures** → ME Team (Priority: High, Criticality: Critical)
- **Connection timeout (0x20)** → RF Team + AP Team (Priority: High, Criticality: Critical if persistent)
- **GATT operation failures** → ESL Firmware Team (Priority: High, Criticality: High)
- **TCP/UDS failures** → Network Team (Priority: High, Criticality: Critical)
- **User config errors** → User Support (Priority: Medium, Criticality: Medium)
- **AP rejection** → AP Team (Priority: High, Criticality: Critical)
- **State machine issues** → ME Team (Priority: High, Criticality: High)

### Acronyms
[Source: Answer 2]
- **QESL:** Qualcomm Electronic Shelf Label
- **ME:** Management Entity
- **AP:** Access Point
- **ESL:** Electronic Shelf Label
- **GATT:** Generic Attribute Profile (Bluetooth)
- **CAP:** Connectable ADV Packet
- **UDS:** Unix Domain Socket
- **TCP:** Transmission Control Protocol
- **EIID:** ESL Instance ID
- **GID:** Group ID
- **RSRP:** Reference Signal Received Power (RF metric)
- **RSRQ:** Reference Signal Received Quality (RF metric)
- **CCCD:** Client Characteristic Configuration Descriptor
- **QESL CP:** QESL Control Point (GATT characteristic)
- **ECP:** ESL Control Point
- **OTAU:** Over-The-Air Update
- **PAwMR:** Periodic Advertising with Responses
- **ASP:** Advertising Synchronization Packet
- **ERP:** Extended Response Packet
- **CLI:** Command Line Interface
- **BD_ADDR:** Bluetooth Device Address
- **FW:** Firmware
- **BLER:** Block Error Rate
- **CQI:** Channel Quality Indicator
- **MCS:** Modulation and Coding Scheme

### Additional Information

**QESL System Architecture Overview:** [Source: Answer 2, Section 1]
- **Components:** ME (Management Entity), AP (Access Point), ESL (Electronic Shelf Label)
- **Software:** qesl_me, qesl_me_agent, qesl_ap_daemon, ESL device firmware
- **Communication:** qesl_me_agent ↔ qesl_ap_daemon (UDS), qesl_me_agent ↔ qesl_me (TCP), qesl_ap_daemon ↔ ESL (Bluetooth)

**QESL Four Main Functional Blocks:** [Source: Answer 2, Section 1]
1. **Onboarding:** Configure ESL for AP synchronization and security checks (connection-oriented, GATT server exposed)
2. **BulkTransfer:** Price image update and OTAU (firmware update)
3. **Remote GATT Request:** Read/configure ESL characteristics via remote GATT operations
4. **PAwMR:** AP operations related to ASP and ERP collection

**qesl_me Thread Architecture (6 Threads):** [Source: Answer 2, Section 2]
1. **Main Thread (THREAD_ID_MAIN):** Core business logic (AP registration, ESL association/disassociation, advertising, status updates, GATT requests, blacklist, CLI)
2. **Error Handler Thread (THREAD_ID_ERROR_HANDLER):** Error message processing and error code management
3. **CSV File Handler Thread (THREAD_ID_CSV_FILE_HANDLER):** CSV file operations (connection metrics, CMU stats, RSSI stats, absolute time stats, ESL CMS stats)
4. **Timeout Event Handler Thread (THREAD_ID_TIME_OUT_HANDLER):** Timeout events (group info updates, AP info updates, automatic scheduling timeouts)
5. **Database Handler Thread (THREAD_ID_DB_HANDLER):** Database operations (inserts and updates to ESL database)
6. **BOTA Handler Thread (THREAD_ID_BOTA_HANDLER):** Bluetooth Over-The-Air firmware upgrades (init, start, abort, response processing)

**qesl_me Software Layered Design:** [Source: Answer 2, Section 2]
- **Top Layer:** eslMe (main interface and control logic)
- **Second Layer:** eslAp (access point functionality and communications)
- **Third Layer:** eslGroup (group-based operations and management)
- **Fourth Layer:** eslDevice (device implementations: qeslDeviceLegacyV1, qeslDeviceLegacyV2, qeslDeviceAdvanced, qeslDeviceRevAK, sigEslDevice)

**qesl_me_agent Components:** [Source: Answer 2, Section 2]
- **TCP Client:** Communicates with qesl_me (downstream thread: TCP Rx, upstream thread: TCP Tx)
- **UDS Client:** Communicates with qesl_ap_daemon (downstream thread: UDS Tx, upstream thread: UDS Rx)
- **Message Queue:** Sends forwarding messages in queue in case of network latency

**Onboarding Trigger:** [Source: Answer 2, Section 3]
- ME sends Command 0x08 (AssociateESL) to qesl_ap_daemon
- Request includes: Target ESL address/parameters, list of characteristics to read/write during onboarding

**Onboarding Database Preparation:** [Source: Answer 2, Section 4]
- ME reads ESL database before each onboarding
- Database contains: Hash for each snapshot, all characteristics with handles and UUIDs for each Service
- Handles used during onboarding flow: QESL_CP, Absolute Time, CCCD handles, etc.

**Onboarding 12-Step Process (ME Perspective):** [Source: Answer 2, Section 5]
0. Device Discovery (ESL broadcasts CAP, AP reports to ME)
1. Add device in database (CLI: add_esl_in_database)
2. Command Initiation (CLI: associate_esl or associate_multi_esl)
3. CLI Parameter Validation
4. CAP Availability Check
5. Security & Payload Generation (random Pair PIN, Authentication Token, Claims, IV, Nonce, Hash validation, Secure Onboarding Request, Default GATT Request, Bulk Request)
6. Transaction Identification (unique Transaction ID generated)
7. Transmission to AP (Socket API data posted to Tx Thread, sent via TCP to agent, forwarded via UDS to AP daemon, state: UNASSOCIATE → ASSOCIATING)
8. Connection Establishment (AP creates connection, reports status/timestamp to ME)
9. GATT Operations (AP performs Read/Write, reports indications to ME)
10. Link Termination (AP disconnects, reports status/timestamp to ME)
11. Result Reporting (AP sends Event 0x04 to ME)
12. Final Processing & Logging (ME analyzes result, logs success/failure with Error Code)

---

## APPENDIX
