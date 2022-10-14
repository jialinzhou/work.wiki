CREATE TABLE "datatype".pg_datatype (
	smallint_ int2 NOT NULL,
	integer_ int4 NULL,
	bigint_ int8 NULL,
	decimal_ numeric NULL,
	numeric_ numeric NULL,
	real_ float4 NULL,
	double_precision float8 NULL,
	smallserial_ smallserial NOT NULL,
	serial_ serial NOT NULL,
	bigserial_ bigserial NOT NULL,
	char_ bpchar(1) NULL,
	varchar_ varchar NULL,
	CONSTRAINT pg_datatype_pk PRIMARY KEY (smallint_)
);

INSERT INTO "datatype".pg_datatype
(smallint_, integer_, bigint_, decimal_, numeric_, real_, double_precision, smallserial_, serial_, bigserial_, char_, varchar_)
VALUES(1, 0, 111, 11, 'NaN', '-Infinity', 'Infinity', 2, 2, 2, 'q', 'qqq');



CREATE TABLE "datatype".pg_binary_datatype (
	bytea_ bytea NULL,
	id int4 NOT NULL,
	CONSTRAINT pg_binary_datatype_pk PRIMARY KEY (id)
);
INSERT INTO "datatype".pg_binary_datatype
(bytea_, id)
VALUES(decode('5C784445414442454546','hex'), 1);

CREATE TABLE "datatype".pg_datetime (
	id int4 NOT NULL,
	timestamp_ timestamp(0) NULL,
	timestamp_tz timestamptz(0) NULL,
	date_ date NULL,
	time_ time(0) NULL,
	time_tz timetz NULL,
	interval_ interval(0) NULL,
	CONSTRAINT pg_datetime_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".pg_datetime
(id, timestamp_, timestamp_tz, date_, time_, time_tz, interval_)
VALUES(2, '1999-01-08 04:05:06.000', '1999-01-08 04:05:06.000', '1999-01-08', '04:05:06', '04:05:06', '1 year 2 mons'::interval);


CREATE TABLE "datatype".boolean_type (
	id int4 NOT NULL,
	boole bool NULL,
	CONSTRAINT boolean_type_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".boolean_type
(id, boole)
VALUES(3, true);
INSERT INTO "datatype".boolean_type
(id, boole)
VALUES(4, false);

CREATE TYPE mood AS ENUM ('sad', 'ok', 'happy');

CREATE TABLE "datatype".pg_enum (
    id int4 NOT NULL,
    name text,
    current_mood mood,
    CONSTRAINT pg_enum_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".pg_enum
(id, "name", current_mood)
VALUES(0, '111', 'sad');


CREATE TABLE "datatype".pg_geometric (
	id int4 NOT NULL,
	points_ point NULL,
	lines_ line NULL,
	line_seg lseg NULL,
	boxes_ box NULL,
	paths_ path NULL,
	polygons_ polygon NULL,
	circles_ circle NULL,
	CONSTRAINT pg_geometric_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".pg_geometric
(id, points_, lines_, line_seg, boxes_, paths_, polygons_, circles_)
VALUES(1, '1,2'::point, '1,2,3,4'::line, '1,2,3,4'::lseg, '1,2,3,4'::box, '1,2,3,4'::path, '1,2,3,4'::polygon, '1,2,3'::circle);



CREATE TABLE "datatype".pg_network (
	id int4 NOT NULL,
	inet_ inet NULL,
	cidr_ cidr NULL,
	macaddr_ macaddr NULL,
	macaddr8_ macaddr8 NULL,
	CONSTRAINT pg_network_pk PRIMARY KEY (id)
);


INSERT INTO "datatype".pg_network
(id, inet_, cidr_, macaddr_, macaddr8_)
VALUES(1, '192.168.0.1/24'::inet, '192.168.100.128/25'::cidr, '08:00:2b:01:02:03'::macaddr, '08:00:2b:01:02:03:04:05'::macaddr8);


CREATE TABLE "datatype".pg_bit (
	id int4 NOT NULL,
	bit_ bit(1) NULL,
	bit_var varbit NULL,
	CONSTRAINT pg_bit_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".pg_bit
VALUES (3,B'1'::bit(1), B'101');


CREATE TABLE "datatype".pg_textsearch (
	id int4 NOT NULL,
	tsvector_ tsvector NULL,
	tsquery tsquery NULL,
	CONSTRAINT pg_textsearch_pk PRIMARY KEY (id)
);


INSERT INTO "datatype".pg_textsearch
(id, tsvector_, tsquery)
VALUES(2, '''a'' ''and'' ''ate'' ''cat'' ''fat'' ''mat'' ''on'' ''rat'' ''sat'''::tsvector, '''fat'' & ''rat'''::tsquery);


CREATE TABLE "datatype".pg_uuid (
	id int4 NOT NULL,
	uuid_ uuid NULL,
	CONSTRAINT pg_uuid_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".pg_uuid
(id, uuid_)
VALUES(1, 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'::uuid);


CREATE TABLE "datatype".pg_xml (
	id int4 NOT NULL,
	xml_ xml NULL,
	CONSTRAINT pg_xml_pk PRIMARY KEY (id)
);

insert into "datatype".pg_xml
values(2, xml '<foo>bar</foo>'
'<foo>bar</foo>'::xml);


CREATE TABLE "datatype".pg_json (
	id int4 NOT NULL,
	json_ json NULL,
	CONSTRAINT pg_json_pk PRIMARY KEY (id)
);

INSERT INTO "datatype".pg_json
(id, json_)
VALUES(2, '{"bar": "baz", "balance": 7.77, "active":false}'::json::json);

CREATE TABLE "datatype".pg_arr (
    name            text,
    pay_by_quarter  integer[],
    schedule        text[][]
);

INSERT INTO "datatype".pg_arr
    VALUES ('Bill',
    '{10000, 10000, 10000, 10000}',
    '{{"meeting", "lunch"}, {"training", "presentation"}}');
    
  
  
CREATE TABLE "datatype".pg_range (
	room int4 NOT NULL,
	during tsrange NULL,
	int4range_ int4range NULL,
	int8range_ int8range NULL,
	numrange_ numrange NULL,
	tstzrange_ tstzrange NULL,
	daterange_ daterange NULL,
	CONSTRAINT pg_range_pk PRIMARY KEY (room)
);

INSERT INTO "datatype".pg_range
(room, during, int4range_, int8range_, numrange_, tstzrange_, daterange_)
VALUES(1, '["2010-01-01 14:30:00","2010-01-01 15:30:00")'::tsrange, '[11,20)'::int4range, '[11,20)'::int8range, '(1,2)'::numrange, '["2010-01-01 14:30:00+08","2010-01-01 15:30:00+08")'::tstzrange, '[2010-01-01,2010-02-01)'::daterange);

