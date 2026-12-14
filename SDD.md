PROCEDURE verifyQRCheckIn(qrCodeID, donorID, campaignID)
    INPUT:  qrCodeID (String), donorID (Integer), campaignID (Integer)
    OUTPUT: ResultMessage (String)

    BEGIN
        // Step 1: Validate the input
        IF qrCodeID IS EMPTY OR donorID IS NULL OR campaignID IS NULL THEN
            RETURN "Error: Invalid check-in request"
        END IF

        // Step 2: Validate the campaign and the QR code
        campaign <- QueryCampaign(campaignID)

        IF campaign DOES NOT EXIST THEN
            RETURN "Error: Invalid campaign"
        END IF

        IF campaign.campaign_status IS NOT "Active" THEN
            RETURN "Error: Campaign is not active"
        END IF

        IF currentDate IS NOT campaign.campaign_date
           OR currentTime IS BEFORE campaign.start_time
           OR currentTime IS AFTER campaign.end_time THEN
            RETURN "Error: Check-in is outside campaign hours"
        END IF

        IF QRCodeExists(qrCodeID) IS FALSE THEN
            RETURN "Error: Invalid QR code"
        END IF

        IF qrCodeID IS NOT EQUAL TO campaign.qr_code_id THEN
            RETURN "Error: Incorrect campaign QR code"
        END IF

        // Step 3: Verify that the donor is registered
        registration <- FindRegistration(donorID, campaignID)

        IF registration DOES NOT EXIST THEN
            RETURN "Error: Donor is not registered"
        END IF

        IF registration.registration_status IS "Cancelled" THEN
            RETURN "Error: Registration has been cancelled"
        END IF

        // Step 4: Prevent duplicate check-in
        IF CheckInExists(registration.registration_id) IS TRUE THEN
            RETURN "Error: Donor already checked in"
        END IF

        // Step 5: Record arrival (all-or-nothing)
        BEGIN TRANSACTION
            checkIn.registration_id <- registration.registration_id
            checkIn.checkin_time    <- currentDateTime
            checkIn.qr_code_id      <- qrCodeID
            checkIn.checkin_status  <- "Verified"
            SaveCheckIn(checkIn)

            registration.registration_status <- "Checked-In"
            SaveRegistration(registration)

            queueResult <- CALL assignQueueNumber(donorID, campaignID)

            IF queueResult IS AN ERROR THEN
                ROLLBACK TRANSACTION
                RETURN "Error: Unable to join queue, please see staff"
            END IF
        COMMIT TRANSACTION

        RETURN "Check-in successful"
    END
END PROCEDURE