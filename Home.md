# Script - VetManager
Script utilizado para criar as tabelas e inserir alguns dados para rodar o projeto VetManager.

```sql
USE vetmanager;

CREATE TABLE Addresses (
  Id int NOT NULL PRIMARY KEY,
  ZipCode varchar(10) NOT NULL,
  Street varchar(255) NOT NULL,
  Number varchar(5) NOT NULL,
  District varchar(255) NOT NULL,
  City varchar(255) NOT NULL,
  State varchar(255) NOT NULL
);

INSERT INTO Addresses VALUES (1, '76805-431', 'Dom Pedro II', '8057', 'Santo Antônio', 'Rio de Janeiro', 'Rio de Janeiro');
INSERT INTO Addresses VALUES (2, '57275-964', 'Quinze de Novembro', '7270', 'São Cristóvão', 'Mogi das Cruzes', 'São Paulo');
INSERT INTO Addresses VALUES (3, '69928-374', 'Castro Alves', '5479', 'Centro', 'Governador Valadares', 'Minas Gerais');

CREATE TABLE Hospitals (
  Id int NOT NULL PRIMARY KEY,
  Name varchar(255) NOT NULL,
  Telephone1 varchar(255) NOT NULL,
  Telephone2 varchar(255) NOT NULL,
  AddressId int NOT NULL
);

INSERT INTO Hospitals VALUES (1, 'Vet Unidade Santo Antônio', '3385-7071', '2271-4607', 1);
INSERT INTO Hospitals VALUES (2, 'Vet Unidade São Cristóvão', '2603-6214', '3796-5498', 2);
INSERT INTO Hospitals VALUES (3, 'Vet Unidade Centro de Minas', '3742-1847', '2230-9695', 3);

CREATE TABLE Tutors (
  Id int NOT NULL PRIMARY KEY,
  Name varchar(255) NOT NULL,
  Cpf varchar(15) NOT NULL,
  AddressId int NOT NULL,
  Telephone varchar(16) NOT NULL
);

INSERT INTO Tutors VALUES (1, 'Lidi', '254.431.910-04', 1, '(11) 93939-0450');
INSERT INTO Tutors VALUES (2, 'Ziziton', '150.943.500-05', 2, '(11) 91583-0552');

CREATE TABLE Patients (
  Id int NOT NULL PRIMARY KEY,
  Name varchar(255) NOT NULL,
  Age int(3) NOT NULL,
  Species varchar(255) NOT NULL,
  BloodType varchar(5) NOT NULL,
  TutorId int NOT NULL
);

INSERT INTO Patients VALUES (1, 'Francisco', 13, 'Papagaio', 'A+', 1);
INSERT INTO Patients VALUES (2, 'Chico', 5, 'Periquito', 'B-', 1);
INSERT INTO Patients VALUES (3, 'Valdira', 44, 'Tartaruga', 'O+', 2);

CREATE TABLE Doctors (
  Id int NOT NULL PRIMARY KEY,
  Name varchar(255) NOT NULL,
  Speciality varchar(255) NOT NULL,
  Cpf varchar(255) NOT NULL,
  AddressId int NOT NULL,
  Telephone varchar(255) NOT NULL
);

CREATE TABLE Anamnesis (
  Id int NOT NULL PRIMARY KEY,
  PatientId int NOT NULL,
  Symptoms varchar(255) NOT NULL,
  Diagnosis varchar(255) NOT NULL,
  Observations varchar(255) NOT NULL
);

```