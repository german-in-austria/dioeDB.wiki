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

### Ort Zuordnungen
```
WITH RECURSIVE ortzuordnungen AS (
		SELECT
			adm.id,
			id_ort1_id,
			orta.histor,
			(CASE WHEN length(orta.namekurz) > 0 THEN orta.namekurz ELSE orta.namelang END) as ort_name,
			id_ort2_id,
			"vonDat_start" as von_datum,
			(CASE WHEN "bisDat_end" != null THEN "bisDat_end" ELSE "bisDat_start" END) as bis_datum,
			id_quelle_id,
			orta.adm_lvl_id
		FROM "MioeDB_tbl_adm_zuordnung" adm
		LEFT JOIN (
			SELECT ma.id as id, ma.histor_ort as histor, ma.adm_lvl_id as adm_lvl_id, oa.ort_namekurz as namekurz, oa.ort_namelang as namelang
			FROM "MioeDB_tbl_mioe_orte" ma 
			LEFT JOIN "OrteDB_tbl_orte" oa ON ma.id_orte_id = oa.id
		) as orta on adm.id_ort1_id = orta.id
		WHERE
			id_ort1_id = 193  -- GESUCHTE ORTSID
	UNION 
		SELECT
			z.id,
			z.id_ort1_id,
			ortb.histor,
			(CASE WHEN length(ortb.namekurz) > 0 THEN ortb.namekurz ELSE ortb.namelang END) as ort_name,
			z.id_ort2_id,
			z."vonDat_start" as von_datum,
			(CASE WHEN z."bisDat_end" != null THEN z."bisDat_end" ELSE z."bisDat_start" END) as bis_datum,
			z.id_quelle_id,
			ortb.adm_lvl_id
		FROM "MioeDB_tbl_adm_zuordnung" z
		LEFT JOIN (
			SELECT mb.id as id, mb.histor_ort as histor, mb.adm_lvl_id as adm_lvl_id, ob.ort_namekurz as namekurz, ob.ort_namelang as namelang
			FROM "MioeDB_tbl_mioe_orte" mb 
			LEFT JOIN "OrteDB_tbl_orte" ob ON mb.id_orte_id = ob.id
		) as ortb on z.id_ort1_id = ortb.id
		INNER JOIN ortzuordnungen o ON o.id_ort2_id = z.id_ort1_id
) 

SELECT *
FROM ortzuordnungen
ORDER BY adm_lvl_id ASC, von_datum ASC
```

### Bezirke ermitteln
```
WITH RECURSIVE ortzuordnungen AS (
	SELECT
		adm.id,
		id_ort1_id,
		orta.histor,
		(CASE WHEN length(orta.namekurz) > 0 THEN orta.namekurz ELSE orta.namelang END) as ort_name,
		id_ort2_id,
		"vonDat_start" as von_datum,
		(CASE WHEN "bisDat_end" != null THEN "bisDat_end" ELSE "bisDat_start" END) as bis_datum,
		"bisDat_end",
		"bisDat_start",
		id_quelle_id,
		orta.adm_lvl_id
	FROM "MioeDB_tbl_adm_zuordnung" adm
	LEFT JOIN (
		SELECT ma.id as id, ma.histor_ort as histor, ma.adm_lvl_id as adm_lvl_id, oa.ort_namekurz as namekurz, oa.ort_namelang as namelang
		FROM "MioeDB_tbl_mioe_orte" ma
		LEFT JOIN "OrteDB_tbl_orte" oa ON ma.id_orte_id = oa.id
	) as orta on adm.id_ort1_id = orta.id
	WHERE
		id_ort1_id = 265  -- GESUCHTE ORTSID 193
	UNION
	SELECT 
		z.id,
		z.id_ort1_id,
		ortb.histor,
		(CASE WHEN length(ortb.namekurz) > 0 THEN ortb.namekurz ELSE ortb.namelang END) as ort_name,
		z.id_ort2_id,
		z."vonDat_start" as von_datum,
		(CASE WHEN z."bisDat_end" IS NOT null THEN z."bisDat_end" ELSE z."bisDat_start" END) as bis_datum,
		z."bisDat_end",
		z."bisDat_start",
		z.id_quelle_id,
		ortb.adm_lvl_id
	FROM "MioeDB_tbl_adm_zuordnung" z
	LEFT JOIN (
		SELECT mb.id as id, mb.histor_ort as histor, mb.adm_lvl_id as adm_lvl_id, ob.ort_namekurz as namekurz, ob.ort_namelang as namelang
		FROM "MioeDB_tbl_mioe_orte" mb
		LEFT JOIN "OrteDB_tbl_orte" ob ON mb.id_orte_id = ob.id
	) as ortb on z.id_ort1_id = ortb.id
	INNER JOIN ortzuordnungen o ON o.id_ort2_id = z.id_ort1_id
)
SELECT ortzuordnungen.*
FROM ortzuordnungen
```

### Gerichtsbezirk nach Jahr ermitteln
```
WITH jahre AS (
	SELECT EXTRACT(YEAR FROM erheb_datum) AS year
	FROM "MioeDB_tbl_volkszaehlung"
	GROUP BY EXTRACT(YEAR FROM erheb_datum)
	ORDER BY year ASC
)

SELECT m_orte.id as mioid, ozby.*
FROM
	"MioeDB_tbl_mioe_orte" as m_orte,
	LATERAL (
		SELECT ARRAY_AGG(json_build_array(ozad.*)) as jahrdaten
		FROM (
			SELECT jahre.year, oz.*
			FROM jahre,
				LATERAL (
					WITH RECURSIVE ortzuordnungen AS (
						SELECT
							adm.id,
							id_ort1_id,
							orta.histor,
							(CASE WHEN length(orta.namekurz) > 0 THEN orta.namekurz ELSE orta.namelang END) as ort_name,
							id_ort2_id,
							"vonDat_start" as von_datum,
							(CASE WHEN "bisDat_end" != null THEN "bisDat_end" ELSE "bisDat_start" END) as bis_datum,
							id_quelle_id,
							orta.adm_lvl_id
						FROM "MioeDB_tbl_adm_zuordnung" adm
						LEFT JOIN (
							SELECT ma.id as id, ma.histor_ort as histor, ma.adm_lvl_id as adm_lvl_id, oa.ort_namekurz as namekurz, oa.ort_namelang as namelang
							FROM "MioeDB_tbl_mioe_orte" ma
							LEFT JOIN "OrteDB_tbl_orte" oa ON ma.id_orte_id = oa.id
						) as orta on adm.id_ort1_id = orta.id
						WHERE
							id_ort1_id = m_orte.id  -- GESUCHTE ORTSID 193
                                                        AND (
                                                            date_part('year', "bisDat_start") >= jahre.year
                                                            OR date_part('year', "bisDat_end") >= jahre.year
                                                            OR ("bisDat_start" IS NULL AND "bisDat_end" IS NULL)
                                                        )
                                                        AND (
                                                            date_part('year', "vonDat_start") <= jahre.year
                                                            OR date_part('year', "vonDat_end") <= jahre.year
                                                            OR ("vonDat_start" IS NULL AND "vonDat_end" IS NULL)
                                                        )
					UNION
						SELECT 
							z.id,
							z.id_ort1_id,
							ortb.histor,
							(CASE WHEN length(ortb.namekurz) > 0 THEN ortb.namekurz ELSE ortb.namelang END) as ort_name,
							z.id_ort2_id,
							z."vonDat_start" as von_datum,
							(CASE WHEN z."bisDat_end" != null THEN z."bisDat_end" ELSE z."bisDat_start" END) as bis_datum,
							z.id_quelle_id,
							ortb.adm_lvl_id
						FROM "MioeDB_tbl_adm_zuordnung" z
						LEFT JOIN (
							SELECT mb.id as id, mb.histor_ort as histor, mb.adm_lvl_id as adm_lvl_id, ob.ort_namekurz as namekurz, ob.ort_namelang as namelang
							FROM "MioeDB_tbl_mioe_orte" mb
							LEFT JOIN "OrteDB_tbl_orte" ob ON mb.id_orte_id = ob.id
						) as ortb on z.id_ort1_id = ortb.id
						INNER JOIN ortzuordnungen o ON o.id_ort2_id = z.id_ort1_id
						WHERE
							ortb.adm_lvl_id < 4
							AND (
								date_part('year', z."bisDat_start") >= jahre.year
								OR date_part('year', z."bisDat_end") >= jahre.year
								OR (z."bisDat_start" IS NULL AND z."bisDat_end" IS NULL)
							)
							AND (
								date_part('year', z."vonDat_start") <= jahre.year
								OR date_part('year', z."vonDat_end") <= jahre.year
								OR (z."vonDat_start" IS NULL AND z."vonDat_end" IS NULL)
							)
					), ortzuordnungjahr AS (
						SELECT *
						FROM ortzuordnungen
						WHERE adm_lvl_id = 3
						ORDER BY von_datum DESC
						LIMIT 1
					)
					SELECT * FROM ortzuordnungjahr
				) AS oz
		) AS ozad
	) as ozby
-- LIMIT 10
```