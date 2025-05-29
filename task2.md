# Please write your answers for Task 2 here ...
Activity 1:

SELECT name, rank FROM crew;

Activity 2:

SELECT ship_name, ship_type FROM ships;

Activity 3:

SELECT map_name, treasure_location FROM maps;

Activity 4:

SELECT c.name AS pirate, s.ship_name AS ship FROM crew c JOIN ships s ON c.ship_id = s.ship_id;

Activity 5:

SELECT start_location, end_location, distance_km FROM routes ORDER BY distance_km DESC LIMIT 1;

Activity 6:

SELECT rank, COUNT(*) AS num_pirates FROM crew GROUP BY rank;
Answer:
Captain   1
First Mate  1
Pirate 3

Activity 7:

SELECT m.map_name, m.treasure_location FROM maps m JOIN ships s ON m.map_id = s.ship_id WHERE s.ship_name = 'The Black Pearl';

Activity 8:

SELECT s.ship_name, COUNT(*) AS crew_count FROM ships s JOIN crew c ON s.ship_id = c.ship_id GROUP BY s.ship_name ORDER BY crew_count DESC LIMIT 1;

Answer: The Black Pearl

