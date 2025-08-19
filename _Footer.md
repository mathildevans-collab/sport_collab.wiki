_ **Entity à créer : **_

**1 - Utilisateur : **

id (Long) — identifiant unique

nom (String)

email (String)

motDePasse (String)

age (Integer)

poids (Double)

sexe (String)

taille (Double)

**-2 - Séance:**

id (Long)

utilisateur (User) — relation ManyToOne

titre (String)

description (String)

date (LocalDateTime)

duree (Integer) — durée en minutes

exercices (List<Exercice>) — relation OneToMany

**-3- Exercice:**

id (Long)

nom (String)

series (Integer)

repetitions (Integer)

duree (Integer) — optionnel, en minutes, si l’exercice est basé sur le temps

seance (Session) — relation ManyToOne

**-4 -  Aliment: **

id (Long)

nom (String)

caloriesPour100g (Double)

proteinesPour100g (Double)

lipidesPour100g (Double) 

glucidesPour100g (Double) 

**-5 - Consommations:**

id (Long)

utilisateur (User) — relation ManyToOne

aliment (FoodItem) — relation ManyToOne

date (LocalDateTime)

quantite (Double) — en grammes

**Relations globales**

**Un Utilisateur a plusieurs Séances**

**Une Séance a plusieurs Exercices**

**Un Utilisateur a plusieurs Consommations**

**Chaque Consommation réfère à un Aliment**