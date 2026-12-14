# Blood Donor Queue System SDD
## Section 5.0: PDL Pseudocode (QR-Code Check-In)
PROCEDURE VerifyQRCheckIn(qrCodeID, donorID, campaignID)
  IF qrCodeID IS EMPTY THEN RETURN Error END IF
  queueNum <- AssignNextQueueNumber(donorID, campaignID)
  RETURN queueNum
END PROCEDURE
