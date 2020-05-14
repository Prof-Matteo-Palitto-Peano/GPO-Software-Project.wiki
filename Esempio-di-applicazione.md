## Data Base

## creo la tabella Ricette

create table Ricette ( piatto_id int not null, name varchar (255), Ingredienti varchar (255), Preparazione varchar (255) );

## Inserisco delle ricette
INSERT INTO Ricette VALUES (100, 'Pizza', '1. Farina (200gr), 2. Acqua (300ml), 3. Sale Fino (10gr), 4. Olio (35gr), 5. Lievito (5gr)', 'Cominciate versando il lievito nell’acqua a temperatura ambiente e scioglietelo per bene. Proseguite versando la farina in un recipiente...');

INSERT INTO Ricette VALUES (101, 'Spaghetti', '1. Spaghtti (200gr), 2. Acqua (2 l), 3. Sale (10gr), 4. Olio (35gr), 5. Pomodori (1 Kg)', 'Cominciate portando l’acqua a temperatura di ebollizione e versate, quindi, il sale. Proseguite inserendo gli spaghetti nella pentola...');

INSERT INTO Ricette VALUES (102, 'Torta al cioccolato', '1. Farina (200gr), 2. Acqua (300ml), 3. Zucchero (100gr), 4. Burro (35gr), 5. Uova (2)', 'Cominciate versando la farina nell’acqua a temperatura ambiente e mescolate per bene. Proseguite versando le uova in un recipiente...');

