# 10 ประเทศที่พูดภาษาจีนมากที่สุด

````
SELECT city.Name, countrylanguage.Percentage
FROM city, countrylanguage
WHERE city.CountryCode = countrylanguage.CountryCode
AND countrylanguage.Language = 'Mandarin Chinese'
ORDER BY countrylanguage.Percentage DESC
LIMIT 10
````