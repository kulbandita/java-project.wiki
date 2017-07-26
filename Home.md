# 10 เมืองที่พูดภาษาจีนกลางมากที่สุด

````
SELECT city.Name
FROM city, countrylanguage
WHERE city.CountryCode = countrylanguage.CountryCode
AND countrylanguage.Language = 'Mandarin Chinese'
ORDER BY countrylanguage.Percentage DESC
LIMIT 10
````