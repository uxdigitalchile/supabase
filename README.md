# supabase
Crear los schemas
-- Haz clic en "SQL Editor" en el menú lateral izquierdo (está debajo de "Table Editor").
-- Para Crear schema para UXDigital
-- (uxdigital y taller_construccion_software son ejemplos de schemas)


CREATE SCHEMA IF NOT EXISTS uxdigital;
-- Crear schema para Taller de Construcción de Software
CREATE SCHEMA IF NOT EXISTS taller_construccion_software;

-- Verificar que se crearon correctamente
SELECT schema_name 
FROM information_schema.schemata 
WHERE schema_name IN ('uxdigital', 'taller_construccion_software', 'public')
ORDER BY schema_name;
