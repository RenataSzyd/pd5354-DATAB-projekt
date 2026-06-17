# DATAB-projekt
Student nr pd5354*

## Wyniki zapytań SQL

### Zadanie nr 4 ii
*Wyświetli nazwy testów, w których uczestniczyło więcej niż 30 pacjentów oraz liczbę pacjentów, która je wykonała.*

```SELECT t.test_type,
       COUNT(DISTINCT pt.patient_id) AS liczba_pacjentow
FROM tests t
INNER JOIN patient_test pt
    ON t.test_id = pt.test_id
GROUP BY t.test_type
HAVING COUNT(DISTINCT pt.patient_id) > 30;
```

*Wynik zapytania*

| test\_type | liczba\_pacjentow |
|-------------|----------------------|
| `NGS-panel` | 38  |
| `SNP Array` | 39 |

### Zadanie nr 4 iii
*Wyświetli nazwy testów i obliczoną średnią liczbę wariantów dla każdego testu.*
```
SELECT t.test_type, AVG(r.variants_count) AS avg_variants
FROM tests t
JOIN (
 SELECT test_id, COUNT(*) AS variants_count
 FROM results
 GROUP BY test_id
) r ON r.test_id = t.test_id
GROUP BY t.test_type;
```
*Wynik zapytania*

| test\_type | avg_variants |
|-------------|----------------------|
| `SNP Array` | 3.0000  |
| `NGS-panel` | 3.6857 |
| `WES` | 3.5294  |
| `WGS` | 3.6071 |
