```
SELECT
	m_orte.id as id,
	m_orte.id_orte_id as id_orte,
	(CASE WHEN length(ort.ort_namekurz) > 0 THEN ort.ort_namekurz ELSE ort.ort_namelang END) as ort_name,
	m_orte.histor_ort as histor_ort,
	ort.lat as ortLat,
	ort.lon as ortLon,
	(
		SELECT ARRAY_AGG(json_build_array(zahlen.*))
		FROM (
			SELECT
				EXTRACT(YEAR FROM vz.erheb_datum) as jahr,
				vzData.id_art_id,
				SUM(vzData.anzahl) as sum_anzahl
			FROM "MioeDB_tbl_vz_daten" as vzData
			INNER JOIN "MioeDB_tbl_volkszaehlung" vz ON ( vzData.id_vz_id = vz.id )
			WHERE
				vzData.id_mioe_ort_id = m_orte.id
-- 				AND EXTRACT(YEAR FROM vz.erheb_datum) = 1880
-- 				AND vzData.id_art_id = 1
			GROUP BY jahr, vzData.id_art_id
			ORDER BY jahr ASC, vzData.id_art_id ASC
		) as zahlen
	)
FROM "MioeDB_tbl_mioe_orte" as m_orte
LEFT JOIN "OrteDB_tbl_orte" ort ON m_orte.id_orte_id = ort.id
-- WHERE (
-- 		SELECT COUNT(vz_data.id)
-- 		FROM "MioeDB_tbl_vz_daten" vz_data
-- 		INNER JOIN "MioeDB_tbl_volkszaehlung" vz ON ( vz_data.id_vz_id = vz.id )
-- 		WHERE
-- 			vz_data.id_mioe_ort_id = m_orte.id
-- -- 			AND EXTRACT(YEAR FROM vz.erheb_datum) = 1880
-- -- 			AND vz_data.id_art_id = 1
-- 	) > 0
ORDER BY ort_name
```

### Verfügbare Jahre ermitteln
```
SELECT EXTRACT(YEAR FROM erheb_datum) AS year
FROM "MioeDB_tbl_volkszaehlung"
GROUP BY EXTRACT(YEAR FROM erheb_datum)
ORDER BY year ASC
```

```
SELECT arten.id_art_id, arten.art_name
FROM (
    SELECT DISTINCT
        "MioeDB_tbl_art_in_vz".id,
        "MioeDB_tbl_art_in_vz".id_art_id,
        "MioeDB_tbl_art_daten".art_name,
        "MioeDB_tbl_art_in_vz".reihung
    FROM "MioeDB_tbl_art_in_vz"
    INNER JOIN "MioeDB_tbl_volkszaehlung" ON ( "MioeDB_tbl_art_in_vz"."id_vz_id" = "MioeDB_tbl_volkszaehlung"."id" )
    INNER JOIN "MioeDB_tbl_art_daten" ON ( "MioeDB_tbl_art_in_vz"."id_art_id" = "MioeDB_tbl_art_daten"."id" )
    WHERE EXTRACT(YEAR FROM "MioeDB_tbl_volkszaehlung"."erheb_datum") = 1934
    ORDER BY "MioeDB_tbl_art_in_vz"."reihung" ASC, "MioeDB_tbl_art_daten"."art_name" ASC
) as arten
GROUP BY arten.id_art_id, arten.art_name
```

```
WITH aJahrArt AS (
	SELECT DISTINCT
		"MioeDB_tbl_art_in_vz".id,
		"MioeDB_tbl_art_in_vz".id_art_id,
		"MioeDB_tbl_art_daten".art_name,
		"MioeDB_tbl_art_in_vz".reihung,
		EXTRACT(YEAR FROM "MioeDB_tbl_volkszaehlung"."erheb_datum") as jahr,
		ROW_NUMBER() OVER (
			PARTITION BY
				"MioeDB_tbl_art_in_vz".id_art_id,
				EXTRACT(YEAR FROM "MioeDB_tbl_volkszaehlung"."erheb_datum")
			ORDER BY
				EXTRACT(YEAR FROM "MioeDB_tbl_volkszaehlung"."erheb_datum") ASC,
				"MioeDB_tbl_art_in_vz"."reihung" ASC,
				"MioeDB_tbl_art_daten"."art_name" ASC
		) as rk
	FROM "MioeDB_tbl_art_in_vz"
	INNER JOIN "MioeDB_tbl_volkszaehlung" ON ( "MioeDB_tbl_art_in_vz"."id_vz_id" = "MioeDB_tbl_volkszaehlung"."id" )
	INNER JOIN "MioeDB_tbl_art_daten" ON ( "MioeDB_tbl_art_in_vz"."id_art_id" = "MioeDB_tbl_art_daten"."id" )
-- 	WHERE EXTRACT(YEAR FROM "MioeDB_tbl_volkszaehlung"."erheb_datum") = 1880
	ORDER BY jahr ASC, "MioeDB_tbl_art_in_vz"."reihung" ASC, "MioeDB_tbl_art_daten"."art_name" ASC
), xJahrArt AS (
	SELECT
		jahrArt.jahr,
		jahrArt.id_art_id,
		jahrArt.art_name,
		jahrArt.reihung
	FROM aJahrArt jahrArt
	WHERE jahrArt.rk = 1
)

SELECT
	jahrArt.jahr,
	jahrArt.id_art_id,
	jahrArt.art_name
FROM xJahrArt jahrArt
```