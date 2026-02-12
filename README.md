1) Quais os posts com mais like e quem publicou
MATCH (p:Post)<-[r:REACTED {type:'LIKE'}]-(:User)
WITH p, COUNT(r) AS likes
MATCH (author:User)-[:POSTED]->(p)
RETURN p AS post, author, likes
ORDER BY likes DESC
LIMIT 1;

2) Quais os 5 usuários mais seguidos
MATCH (:User)-[:SEGUE]→(x:User)
RETURN x, COUNT(*) AS seguidores
ORDER BY seguidores DESC
LIMIT 5;

3) Perfis com mesma faixa etária (0 a 5 anos), preferencia por videogames de corrida e filmes de ação. Consideramos que os interesses estão com propriedades booleanas. 
WITH $userId AS uid, 5 AS janela
MATCH (me:User {id: uid})
WITH me, duration.inYears(me.dateOfBirth, date()).years AS myAge, janela
MATCH (u:User)
WHERE u.id <> me.id
AND abs(duration.inYears(u.dateOfBirth, date()).years - myAge) <= janela
AND coalesce(u.likesRacingGames, false) = true
AND coalesce(u.likesActionMovies, false) = true
AND coalesce(me.likesRacingGames, false) = true
AND coalesce(me.likesActionMovies, false) = true
RETURN
u.id AS userId,
duration.inYears(u.dateOfBirth, date()).years AS idade,
abs(duration.inYears(u.dateOfBirth, date()).years - myAge) AS diffIdade
ORDER BY diffIdade, userId
LIMIT 100;

4) Pessoas com interesses semelhantes. Dado um usuário inicial.
MATCH (a:User {name:’Joao’})-[:REAGIU {tipo:’LIKES’}]→(t:Post)←[:REAGIU{tipo:’LIKES’}]-(u:User)
WHERE u <> a
RETURN u, count(t) AS score
ORDER BY score DESC
