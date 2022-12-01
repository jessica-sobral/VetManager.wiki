# Script - VetManager
Script utilizado para criar as tabelas e inserir alguns dados para rodar o projeto VetManager.

```sql
USE vetmanager;

CREATE TABLE Addresses (
  Id INT NOT NULL,
  ZipCode INT NOT NULL,
  Street VARCHAR(255) NOT NULL,
  Number VARCHAR(5) NOT NULL,
  District VARCHAR(255) NOT NULL,
  City VARCHAR(255) NOT NULL,
  State VARCHAR(255) NOT NULL
);

ALTER TABLE Addresses ADD CONSTRAINT addresses_pk PRIMARY KEY (Id);
ALTER TABLE Addresses ADD CONSTRAINT zipcode_ck CHECK(LENGTH(ZipCode) = 8);

INSERT INTO Addresses VALUES (1, 76805431, 'Dom Pedro II', '8057', 'Santo Antônio', 'Rio de Janeiro', 'Rio de Janeiro');
INSERT INTO Addresses VALUES (2, 57275964, 'Quinze de Novembro', '7270', 'São Cristóvão', 'Mogi das Cruzes', 'São Paulo');
INSERT INTO Addresses VALUES (3, 69928374, 'Castro Alves', '5479', 'Centro', 'Governador Valadares', 'Minas Gerais');

CREATE TABLE Hospitals (
  Id INT NOT NULL,
  Name VARCHAR(255) NOT NULL,
  Telephone1 VARCHAR(255) NOT NULL,
  Telephone2 VARCHAR(255),
  AddressId INT
);

ALTER TABLE Hospitals ADD CONSTRAINT hospitals_pk PRIMARY KEY (Id);
ALTER TABLE Hospitals ADD CONSTRAINT hospitals_addresses_fk FOREIGN KEY (AddressId) REFERENCES Addresses (Id);

INSERT INTO Hospitals VALUES (1, 'Vet Unidade Santo Antônio', '3385-7071', '2271-4607', 1);
INSERT INTO Hospitals VALUES (2, 'Vet Unidade São Cristóvão', '2603-6214', '3796-5498', 2);
INSERT INTO Hospitals VALUES (3, 'Vet Unidade Centro de Minas', '3742-1847', '2230-9695', 3);

CREATE TABLE Tutors (
  Id INT NOT NULL,
  Name VARCHAR(255) NOT NULL,
  Cpf BIGINT NOT NULL,
  AddressId INT NOT NULL,
  Telephone VARCHAR(16) NOT NULL
);

ALTER TABLE Tutors ADD CONSTRAINT tutors_pk PRIMARY KEY (Id);
ALTER TABLE Tutors ADD CONSTRAINT tutors_addresses_fk FOREIGN KEY (AddressId) REFERENCES Addresses (Id);
ALTER TABLE Tutors ADD CONSTRAINT tutors_cpf_unique UNIQUE (Cpf);
ALTER TABLE Tutors ADD CONSTRAINT tutors_cpf_ck CHECK(LENGTH(Cpf) = 11);

INSERT INTO Tutors VALUES (1, 'Lidi', '25443191004', 1, '(11) 93939-0450');
INSERT INTO Tutors VALUES (2, 'Ziziton', '15094350005', 2, '(11) 91583-0552');

CREATE TABLE Patients (
  Id INT NOT NULL,
  Name VARCHAR(255) NOT NULL,
  BirthDate DATE NOT NULL,
  Species VARCHAR(255) NOT NULL,
  BloodType VARCHAR(5),
  TutorId INT NOT NULL
);

ALTER TABLE Patients ADD CONSTRAINT patients_pk PRIMARY KEY (Id);
ALTER TABLE Patients ADD CONSTRAINT patients_tutors_fk FOREIGN KEY (TutorId) REFERENCES Tutors (Id);
ALTER TABLE Patients ADD CONSTRAINT patients_birthdate_ck CHECK(BirthDate <= SYSDATE());

INSERT INTO Patients VALUES (1, 'Francisco', '2009-06-13', 'Papagaio', 'A+', 1);
INSERT INTO Patients VALUES (2, 'Chico', '2017-03-09', 'Periquito', 'B-', 1);
INSERT INTO Patients VALUES (3, 'Valdira', '1979-02-23', 'Tartaruga', 'O+', 2);

CREATE TABLE Doctors (
  Id INT NOT NULL,
  Name VARCHAR(255) NOT NULL,
  Speciality VARCHAR(255) NOT NULL,
  Cpf BIGINT NOT NULL,
  AddressId INT NOT NULL,
  Telephone VARCHAR(255) NOT NULL
);

ALTER TABLE Doctors ADD CONSTRAINT doctors_pk PRIMARY KEY (Id);
ALTER TABLE Doctors ADD CONSTRAINT doctors_addresses_fk FOREIGN KEY (AddressId) REFERENCES Addresses (Id);
ALTER TABLE Tutors ADD CONSTRAINT doctors_cpf_unique UNIQUE (Cpf);
ALTER TABLE Doctors ADD CONSTRAINT doctors_cpf_ck CHECK(LENGTH(Cpf) = 11);

INSERT INTO Doctors VALUES (1, 'Marília', 'Geral', 38865714430, 3, '(11) 98878-3345');
INSERT INTO Doctors VALUES (2, 'Ricardo', 'Cardiologista', 78836541433, 1, '(11) 2114-3987');
INSERT INTO Doctors VALUES (3, 'Isabel', 'Oncologista', 10144735213, 2, '(11) 93653-4470');

CREATE TABLE Anamnesis (
  Id INT NOT NULL,
  PatientId INT NOT NULL,
  Symptoms VARCHAR(255) NOT NULL,
  Diagnosis VARCHAR(30),
  Observations VARCHAR(255)
);

ALTER TABLE Anamnesis ADD CONSTRAINT anamnesis_pk PRIMARY KEY (Id);
ALTER TABLE Anamnesis ADD CONSTRAINT anamnesis_patients_fk FOREIGN KEY (PatientId) REFERENCES Patients (Id);

INSERT INTO Anamnesis VALUES (1, 1, 'Dores no abdômen', 'Infecção Intestinal', 'Manter em repouso');
INSERT INTO Anamnesis VALUES (2, 2, 'Secreção no ouvido', 'Otite', 'Manter medicação');

CREATE TABLE Procedures (
	Id INT NOT NULL,
    PatientId INT NOT NULL,
    DoctorId INT NOT NULL,
    HospitalId INT NOT NULL,
    DateTime DATETIME NOT NULL,
    Type VARCHAR(20) NOT NULL,
    Description VARCHAR(255)
);

ALTER TABLE Procedures ADD CONSTRAINT anamnesis_pk PRIMARY KEY (Id);
ALTER TABLE Procedures ADD CONSTRAINT procedures_patients_fk FOREIGN KEY (PatientId) REFERENCES Patients (Id);
ALTER TABLE Procedures ADD CONSTRAINT procedures_doctors_fk FOREIGN KEY (DoctorId) REFERENCES Doctors (Id);
ALTER TABLE Procedures ADD CONSTRAINT procedures_hospitals_fk FOREIGN KEY (HospitalId) REFERENCES Hospitals (Id);
ALTER TABLE Procedures ADD CONSTRAINT procedures_datetime_ck CHECK(DateTime <= SYSDATE());

INSERT INTO Procedures VALUES (1, 1, 1, 1, '2019-07-12 12:03:00', 'Vacina', 'Paciente tomou vacina V10');
INSERT INTO Procedures VALUES (2, 1, 2, 1, '2018-11-03 19:15:00', 'Cirurgia', 'Paciente fez cirurgia de remoção de tumor');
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