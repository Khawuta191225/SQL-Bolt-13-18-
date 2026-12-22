# SQL-Bolt-13-18-
SQL Bolt, writing queries.
INSERT INTO movies VALUES (4, "Toy Story 4", "El Directore", 2015, 90);

INSERT INTO boxoffice VALUES (4, 8.7, 340000000, 270000000);

UPDATE movies
SET director = "John Lasseter"
WHERE id = 2;

UPDATE movies
SET year = 1999
WHERE id = 3;

UPDATE movies
SET title = "Toy Story 3", director = "Lee Unkrich"
WHERE id = 11;

DELETE FROM movies
where year < 2005;

DELETE FROM movies
where director = "Andrew Stanton";

CREATE TABLE Database (Name TEXT, Version FLOAT, Download_count INTEGER);

ALTER TABLE Movies
ADD COLUMN Aspect_ratio FLOAT 
    DEFAULT 1.35;

ALTER TABLE Movies
ADD COLUMN Language TEXT 
  DEFAULT 'English';

DROP TABLE Movies;

DROP TABLE BoxOffice;

<img width="578" height="300" alt="Screenshot 2026-12-22 134813" src="https://github.com/user-attachments/assets/364440e4-c204-4a08-9dd5-e1ee07d52b51" />
<img width="380" height="269" alt="Screenshot 2026-12-22 135017" src="https://github.com/user-attachments/assets/57c0be42-20aa-456e-a39b-f06d376aecd7" />
<img width="617" height="302" alt="Screenshot 2026-12-22 135350" src="https://github.com/user-attachments/assets/152f8fa2-fd53-4caf-b346-6c4bfa3a32d0" />
<img width="620" height="292" alt="Screenshot 2026-12-22 144435" src="https://github.com/user-attachments/assets/02a72d4c-545e-430e-8813-e6a32b1a9e22" />
<img width="639" height="338" alt="Screenshot 2026-12-22 144355" src="https://github.com/user-attachments/assets/93e2709d-ca15-4c75-88ee-8c55e80ff5b4" />
<img width="617" height="344" alt="Screenshot 2026-12-22 144230" src="https://github.com/user-attachments/assets/9e1c3477-0280-4521-833b-9847cd6dcfce" />
<img width="596" height="339" alt="Screenshot 2026-12-22 143122" src="https://github.com/user-attachments/assets/ee4181da-623e-42e0-adfa-aae65d59c61b" />
<img width="599" height="344" alt="Screenshot 2026-12-22 142546" src="https://github.com/user-attachments/assets/1d4db4d1-ef34-40f6-929d-6aae86e023b5" />
<img width="587" height="319" alt="Screenshot 2026-12-22 142352" src="https://github.com/user-attachments/assets/1e139d8d-d328-4c5b-b3b5-faa23e9f30fc" />
<img width="596" height="307" alt="Screenshot 2026-12-22 140819" src="https://github.com/user-attachments/assets/6b68c793-6e2e-4f74-8ec9-9d1c6b8337a2" />
<img width="596" height="323" alt="Screenshot 2026-12-22 140648" src="https://github.com/user-attachments/assets/1ce43d33-c026-46d0-ab1c-ff6f0d957e6e" />
<img width="593" height="340" alt="Screenshot 2026-12-22 140059" src="https://github.com/user-attachments/assets/9824028b-12bd-4841-9e62-02c465491fd4" />
<img width="589" height="293" alt="Screenshot 2026-12-22 135655" src="https://github.com/user-attachments/assets/467e5947-9d16-48e2-a476-4a4f7ab33c53" />


