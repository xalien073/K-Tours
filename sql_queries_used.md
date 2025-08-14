CREATE TABLE UserProfile (
  id INT PRIMARY KEY IDENTITY(1,1),  -- AUTO_INCREMENT syntax
  firstName VARCHAR(50) NOT NULL,
  lastName VARCHAR(50) NOT NULL,
  contactNo VARCHAR(20),   
  email VARCHAR(100) UNIQUE NOT NULL,  
  -- Replace with secure password hashing logic (e.g., bcrypt)
  password CHAR(60) NOT NULL
);
-- Auto-incrementing integer for unique ID
-- Consider INT if purely numeric
-- Unique email for user identification
-- Store hashed password using a secure hashing function

CREATE TABLE FamilyTrip (
  id INT PRIMARY KEY IDENTITY(1,1),
  familyMember VARCHAR(255),
  -- Candidate information
  candidateNames VARCHAR(255) NOT NULL,
  contactNumber VARCHAR(20) NOT NULL,
  -- Travel details
  startDate DATE NOT NULL,
  pickupCity VARCHAR(20),
  dropCity VARCHAR(20),
  hotelType VARCHAR(50),
  idProof VARCHAR(50),
);

CREATE TABLE FriendsTrip (
  id INT PRIMARY KEY IDENTITY(1,1),
  totalCandidates INT NOT NULL,
  candidateNames VARCHAR(255) NOT NULL,
  contactNumber1 VARCHAR(20) NOT NULL,
  contactNumber2 VARCHAR(20),
  -- Allow null for optional second contact
  startDate DATE NOT NULL,
  pickupCity VARCHAR(20),
  dropCity VARCHAR(20),
  hotelType VARCHAR(50),
  idProof VARCHAR(50),
);

CREATE TABLE CoupleTrip (
  id INT PRIMARY KEY IDENTITY(1,1),
  candidateName VARCHAR(255) NOT NULL,
  partnerName VARCHAR(255) NOT NULL,
  candidateContact VARCHAR(20) NOT NULL,
  partnerContact VARCHAR(20) NOT NULL,
  startDate DATE NOT NULL,
  pickupCity VARCHAR(20),
  dropCity VARCHAR(20),
  hotelType VARCHAR(50),
  idProof VARCHAR(50),
);
