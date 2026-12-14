
### Module: Registration (PDL)

#### 1. Module Description

The Registration Module of the Mobile-Based Smart Donor Queue Tracking and Alert System is responsible for managing donor account creation and registration for blood donation campaigns. The module ensures that donor information is validated, securely stored and associated with the appropriate blood donation campaign.

The registration process consists of two main procedures: donor account registration and campaign registration. Donor account registration enables new donors to create an account, whereas campaign registration enables existing donors to participate in an available blood donation campaign.

#### 2. Donor Account Registration

**Function:** registerDonorAccount()

**Purpose:** To enable new donors to create an account by providing valid personal information and authentication credentials.

**Input:**
- Full name (String)
- Email address (String)
- Phone number (String)
- Password (String)
- Confirm password (String)

**Output:**
- Registration confirmation OR Error message

```text
PROCEDURE registerDonorAccount(fullName, email,
    phoneNumber, password, confirmPassword)

    INPUT: fullName, email, phoneNumber,
           password, confirmPassword

    OUTPUT: SuccessMessage OR ErrorMessage

    IF fullName IS EMPTY OR email IS EMPTY OR
       phoneNumber IS EMPTY OR password IS EMPTY OR
       confirmPassword IS EMPTY THEN

        RETURN "Please complete the required fields"

    END IF

    IF ValidateEmail(email) IS FALSE THEN
        RETURN "Invalid email address"
    END IF

    IF ValidatePhoneNumber(phoneNumber) IS FALSE THEN
        RETURN "Invalid phone number"
    END IF

    IF password != confirmPassword THEN
        RETURN "Passwords do not match"
    END IF

    existingDonor <- FindDonorByEmail(email)

    IF existingDonor EXISTS THEN
        RETURN "Email address already registered"
    END IF

    passwordHash <- HashPassword(password)

    CREATE new donor record

    SET donor.donor_name = fullName
    SET donor.email = email
    SET donor.phone_number = phoneNumber
    SET donor.password_hash = passwordHash

    saveResult <- SaveDonorRecord(donor)

    IF saveResult IS SUCCESSFUL THEN

        DISPLAY "Registration completed successfully"

        REDIRECT TO LoginInterface

        RETURN "Registration successful"

    ELSE

        RETURN "Registration failed. Please try again"

    END IF

END PROCEDURE
```

#### 3. Campaign Registration

**Function:** registerDonor()

**Purpose:** To allow an existing donor to register for a selected active blood donation campaign while preventing duplicate registrations.

**Input:**
- Donor ID (Integer)
- Campaign ID (Integer)
- Registration details

**Output:**
- Campaign registration confirmation OR Error message

```text
PROCEDURE registerDonor(donorID, campaignID,
    registrationDetails)

    INPUT: donorID, campaignID, registrationDetails

    OUTPUT: SuccessMessage OR ErrorMessage

    IF donorID IS EMPTY OR campaignID IS EMPTY THEN
        RETURN "Required registration details are missing"
    END IF

    donorRecord <- FindDonorByID(donorID)

    IF donorRecord DOES NOT EXIST THEN
        RETURN "Invalid donor"
    END IF

    campaignRecord <- FindCampaignByID(campaignID)

    IF campaignRecord DOES NOT EXIST THEN
        RETURN "Invalid campaign"
    END IF

    IF campaignRecord.campaign_status != "Active" THEN
        RETURN "Campaign is unavailable"
    END IF

    IF ValidateRegistrationDetails(registrationDetails)
       IS FALSE THEN

        RETURN "Invalid registration details"

    END IF

    registrationRecords <-
        RetrieveRegistrationsByDonor(donorID)

    index <- 0

    WHILE index < Length(registrationRecords) DO

        IF registrationRecords[index].campaign_id
           = campaignID THEN

            RETURN "Duplicate registration"

        END IF

        index <- index + 1

    END WHILE

    CREATE new registration record

    SET registration.donor_id = donorID
    SET registration.campaign_id = campaignID
    SET registration.registration_date =
        CurrentDateTime()
    SET registration.registration_status =
        "Registered"

    saveResult <- SaveRegistrationRecord(registration)

    IF saveResult IS SUCCESSFUL THEN

        DISPLAY "Campaign registration successful"

        RETURN "Registration successful"

    ELSE

        RETURN "Unable to complete registration"

    END IF

END PROCEDURE
```

#### 4. Database Entities

| Entity | Attributes | Purpose |
| --- | --- | --- |
| Donor | donor_id, donor_name, email, phone_number, password_hash | Stores donor account information. |
| Campaign | campaign_id, campaign_name, campaign_status | Stores blood donation campaign information. |
| Registration | registration_id, donor_id, campaign_id, registration_date, registration_status | Records donor participation in a selected campaign. |

#### 5. Requirements Traceability

| Requirement ID | Description |
| --- | --- |
| FR-02 | Allows donors to submit registration details for a selected campaign. |
| FR-03 | Validates registration details and prevents duplicate campaign registrations. |
| FR-17 | Allows new donors to create an account and validates the required personal information. |

#### 6. Expected Outcome

The Registration Module ensures that donor accounts and campaign registrations are created accurately and consistently. Input validation, password hashing, duplicate registration prevention and database integrity controls contribute to the reliability and security of the system.

Upon successful campaign registration, the donor's registration status is recorded as "Registered". The donor must subsequently complete QR-Code Based Donor Check-In at the campaign venue before receiving a digital queue number.

#### 7. Design References

- Section 4.3: Data Integrity and Security
- Section 4.4: Data Dictionary
- Section 5.1: Campaign and Registration Component
- Section 6.2.2: Donor Registration Interface
- Section 6.2.3: Donor Home and Campaign Selection Interface
- Section 6.3.2: Donor Registration Interface
- Section 7.1: Functional Requirements