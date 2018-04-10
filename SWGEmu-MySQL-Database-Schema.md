Citadel needs an existing SWGEmu MySQL database in order to function. Below is the current schema of the SWGEmu SQL database as of **4/9/2018**, for reference.

If you are interested in contributing to the Citadel project, we recommend downloading our **Development Environment**, as it contains everything you will need to get started.

If you would like work in your own development environment, keep in mind that in addition to any requirements for Citadel, you will also need a working SWGEmu Development environment so that you can ensure that both are working in unison.

```sql
-- MySQL Administrator dump 1.4
--
-- ------------------------------------------------------
-- Server version	5.1.49-3


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;

/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;


--
-- Create schema swgemu
--

CREATE DATABASE IF NOT EXISTS swgemu;
USE swgemu;

--
-- Definition of table `swgemu`.`account_bans`
--

DROP TABLE IF EXISTS `swgemu`.`account_bans`;
CREATE TABLE  `swgemu`.`account_bans` (
  `ban_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `account_id` int(10) unsigned NOT NULL,
  `issuer_id` int(10) unsigned NOT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `expires` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `reason` tinytext NOT NULL,
  PRIMARY KEY (`ban_id`) USING BTREE
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`account_bans`
--

/*!40000 ALTER TABLE `account_bans` DISABLE KEYS */;
LOCK TABLES `account_bans` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `account_bans` ENABLE KEYS */;

--
-- Definition of table `swgemu`.`character_bans`
--

DROP TABLE IF EXISTS `swgemu`.`character_bans`;
CREATE TABLE  `swgemu`.`character_bans` (
  `ban_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `account_id` int(10) unsigned NOT NULL,
  `issuer_id` int(10) unsigned NOT NULL,
  `galaxy_id` int(11) NOT NULL,
  `name` tinytext NOT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `expires` int(10) unsigned NOT NULL DEFAULT '0',
  `reason` tinytext NOT NULL,
  PRIMARY KEY (`ban_id`) USING BTREE
) ENGINE=MyISAM AUTO_INCREMENT=31 DEFAULT CHARSET=latin1;

--
-- Definition of table `swgemu`.`galaxy_bans`
--

DROP TABLE IF EXISTS `swgemu`.`galaxy_bans`;
CREATE TABLE  `swgemu`.`galaxy_bans` (
  `ban_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `account_id` int(10) unsigned NOT NULL,
  `issuer_id` int(10) unsigned NOT NULL,
  `galaxy_id` int(11) NOT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `expires` int(10) unsigned NOT NULL DEFAULT '0',
  `reason` tinytext NOT NULL,
  PRIMARY KEY (`ban_id`) USING BTREE
) ENGINE=MyISAM AUTO_INCREMENT=23 DEFAULT CHARSET=latin1;


--
-- Definition of table `swgemu`.`account_log`
--

DROP TABLE IF EXISTS `swgemu`.`account_log`;
CREATE TABLE  `swgemu`.`account_log` (
  `acclog_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `account_id` int(10) unsigned NOT NULL,
  `timestamp` datetime NOT NULL,
  `ip_address` varchar(15) NOT NULL,
  PRIMARY KEY (`acclog_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`account_log`
--

/*!40000 ALTER TABLE `account_log` DISABLE KEYS */;
LOCK TABLES `account_log` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `account_log` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`accounts`
--

DROP TABLE IF EXISTS `swgemu`.`accounts`;
CREATE TABLE  `swgemu`.`accounts` (
  `account_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(32) NOT NULL,
  `password` varchar(255) NOT NULL,
  `station_id` int(10) unsigned NOT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `active` tinyint(1) NOT NULL DEFAULT '1',
  `admin_level` tinyint(1) NOT NULL DEFAULT '0',
  `salt` varchar(32) NOT NULL,
  PRIMARY KEY (`account_id`) USING BTREE
) ENGINE=MyISAM DEFAULT CHARSET=latin1 ROW_FORMAT=DYNAMIC;

--
-- Dumping data for table `swgemu`.`accounts`
--

/*!40000 ALTER TABLE `accounts` DISABLE KEYS */;
LOCK TABLES `accounts` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `accounts` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`badge_areas`
--

DROP TABLE IF EXISTS `swgemu`.`badge_areas`;
CREATE TABLE  `swgemu`.`badge_areas` (
  `uid` tinyint(1) unsigned NOT NULL AUTO_INCREMENT,
  `planet_id` tinyint(1) unsigned NOT NULL,
  `x` float NOT NULL,
  `y` float NOT NULL,
  `z` float NOT NULL DEFAULT '0',
  `badge_id` tinyint(1) unsigned NOT NULL,
  PRIMARY KEY (`uid`),
  KEY `SECONDARY` (`planet_id`)
) ENGINE=MyISAM AUTO_INCREMENT=46 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`badge_areas`
--

/*!40000 ALTER TABLE `badge_areas` DISABLE KEYS */;
LOCK TABLES `badge_areas` WRITE;
INSERT INTO `swgemu`.`badge_areas` VALUES  (1,0,5291,1494,1,79),
 (2,0,-5418,-6248,24,80),
 (3,0,6767,-5617,314,81),
 (4,0,1084,4176,18,20),
 (5,0,-6530,5967,398,78),
 (6,1,-3862,-5706,2,84),
 (7,1,-7156,-883,3,85),
 (8,1,-6836,5520,53,31),
 (9,1,4195,5203,9,30),
 (10,2,-6304,753,128,83),
 (11,2,652,-4888,77,25),
 (12,2,-2101,3165,22,26),
 (13,2,-4427,586,22,27),
 (14,2,3558,1554,48,28),
 (15,2,5585,1903,125,82),
 (16,2,3021,1289,96,29),
 (17,3,4596,-2423,10,86),
 (18,3,6051,-2477,261,88),
 (19,3,1454,-3272,1,87),
 (20,3,-4628,-2273,90,89),
 (21,4,-1814,-3086,12,98),
 (22,4,3091,-4638,12,24),
 (23,4,4562,-1156,13,99),
 (24,5,-4614,4261,0,75),
 (25,5,5157,-1646,390,76),
 (26,5,-5828,-93,0,77),
 (27,5,-2066,-5423,5,19),
 (28,6,-1130,4544,77,97),
 (29,6,-5633,-5661,75,96),
 (30,6,3664,-6501,96,95),
 (31,6,7371,169,97,94),
 (32,7,4133,962,6,90),
 (33,7,-2184,2405,20,91),
 (34,7,-2452,3846,39,92),
 (35,7,-4425,-1414,61,93),
 (36,8,-2579,-5500,0,17),
 (37,8,-4512,-2270,35,12),
 (38,8,-6176,-3372,19,16),
 (39,8,-3930,-4425,33,15),
 (40,8,-4650,-4363,55,14),
 (41,8,7428,4563,6,18),
 (42,8,-3969,6267,60,13),
 (43,9,5076,5537,73,23),
 (44,9,-875,-2047,84,22),
 (45,9,519,-646,81,21);
UNLOCK TABLES;
/*!40000 ALTER TABLE `badge_areas` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`characters`
--

DROP TABLE IF EXISTS `swgemu`.`characters`;
CREATE TABLE  `swgemu`.`characters` (
  `character_oid` bigint(20) NOT NULL,
  `account_id` mediumint(8) unsigned NOT NULL DEFAULT '0',
  `galaxy_id` int(5) unsigned NOT NULL DEFAULT '0',
  `firstname` varchar(15) NOT NULL DEFAULT '',
  `surname` varchar(20) DEFAULT NULL,
  `race` tinyint(2) NOT NULL DEFAULT '0',
  `gender` tinyint(1) NOT NULL DEFAULT '0',
  `template` tinytext NOT NULL,
  `creation_date` TIMESTAMP NOT NULL,
  PRIMARY KEY (`character_oid`),
  KEY `acc_idx` (`account_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`characters`
--

/*!40000 ALTER TABLE `characters` DISABLE KEYS */;
LOCK TABLES `characters` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `characters` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`characters_dirty`
--

DROP TABLE IF EXISTS `swgemu`.`characters_dirty`;
CREATE TABLE  `swgemu`.`characters_dirty` (
  `character_oid` bigint(20) NOT NULL,
  `account_id` mediumint(8) unsigned NOT NULL DEFAULT '0',
  `galaxy_id` int(5) unsigned NOT NULL DEFAULT '0',
  `firstname` varchar(15) NOT NULL DEFAULT '',
  `surname` varchar(20) DEFAULT NULL,
  `race` tinyint(2) NOT NULL DEFAULT '0',
  `gender` tinyint(1) NOT NULL DEFAULT '0',
  `template` tinytext NOT NULL,
  `creation_date` TIMESTAMP NOT NULL,
  PRIMARY KEY (`character_oid`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`characters_dirty`
--

/*!40000 ALTER TABLE `characters_dirty` DISABLE KEYS */;
LOCK TABLES `characters_dirty` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `characters_dirty` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`deleted_characters`
--

DROP TABLE IF EXISTS `swgemu`.`deleted_characters`;
CREATE TABLE  `swgemu`.`deleted_characters` (
  `character_oid` bigint(20) NOT NULL,
  `account_id` mediumint(8) unsigned NOT NULL DEFAULT '0',
  `galaxy_id` int(5) unsigned NOT NULL DEFAULT '0',
  `firstname` varchar(15) NOT NULL DEFAULT '',
  `surname` varchar(20) DEFAULT NULL,
  `race` tinyint(2) NOT NULL DEFAULT '0',
  `gender` tinyint(1) NOT NULL DEFAULT '0',
  `template` tinytext NOT NULL,
  `creation_date` TIMESTAMP NOT NULL,
  PRIMARY KEY (`character_oid`),
  KEY `acc_idx` (`account_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`deleted_characters`
--

/*!40000 ALTER TABLE `deleted_characters` DISABLE KEYS */;
LOCK TABLES `deleted_characters` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `deleted_characters` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`galaxy`
--

DROP TABLE IF EXISTS `swgemu`.`galaxy`;
CREATE TABLE  `swgemu`.`galaxy` (
  `galaxy_id` int(5) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL DEFAULT '',
  `address` varchar(100) NOT NULL DEFAULT '',
  `port` int(8) NOT NULL DEFAULT '0',
  `pingport` int(8) DEFAULT NULL,
  `population` int(4) NOT NULL DEFAULT '0',
  PRIMARY KEY (`galaxy_id`)
) ENGINE=MyISAM AUTO_INCREMENT=3 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`galaxy`
--

/*!40000 ALTER TABLE `galaxy` DISABLE KEYS */;
LOCK TABLES `galaxy` WRITE;
INSERT INTO `swgemu`.`galaxy` VALUES  (2,'Core3','127.0.0.1',44463,44462,0);
UNLOCK TABLES;
/*!40000 ALTER TABLE `galaxy` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_file_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_file_table`;
CREATE TABLE  `swgemu`.`mantis_bug_file_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  `title` varchar(250) NOT NULL DEFAULT '',
  `description` varchar(250) NOT NULL DEFAULT '',
  `diskfile` varchar(250) NOT NULL DEFAULT '',
  `filename` varchar(250) NOT NULL DEFAULT '',
  `folder` varchar(250) NOT NULL DEFAULT '',
  `filesize` int(11) NOT NULL DEFAULT '0',
  `file_type` varchar(250) NOT NULL DEFAULT '',
  `date_added` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `content` longblob,
  PRIMARY KEY (`id`),
  KEY `idx_bug_file_bug_id` (`bug_id`),
  KEY `idx_diskfile` (`diskfile`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_file_table`
--

/*!40000 ALTER TABLE `mantis_bug_file_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_file_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_file_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_history_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_history_table`;
CREATE TABLE  `swgemu`.`mantis_bug_history_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  `date_modified` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `field_name` varchar(64) NOT NULL,
  `old_value` varchar(255) NOT NULL,
  `new_value` varchar(255) NOT NULL,
  `type` smallint(6) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `idx_bug_history_bug_id` (`bug_id`),
  KEY `idx_history_user_id` (`user_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_history_table`
--

/*!40000 ALTER TABLE `mantis_bug_history_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_history_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_history_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_monitor_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_monitor_table`;
CREATE TABLE  `swgemu`.`mantis_bug_monitor_table` (
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`user_id`,`bug_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_monitor_table`
--

/*!40000 ALTER TABLE `mantis_bug_monitor_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_monitor_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_monitor_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_relationship_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_relationship_table`;
CREATE TABLE  `swgemu`.`mantis_bug_relationship_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `source_bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  `destination_bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  `relationship_type` smallint(6) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `idx_relationship_source` (`source_bug_id`),
  KEY `idx_relationship_destination` (`destination_bug_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_relationship_table`
--

/*!40000 ALTER TABLE `mantis_bug_relationship_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_relationship_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_relationship_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_table`;
CREATE TABLE  `swgemu`.`mantis_bug_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `reporter_id` int(10) unsigned NOT NULL DEFAULT '0',
  `handler_id` int(10) unsigned NOT NULL DEFAULT '0',
  `duplicate_id` int(10) unsigned NOT NULL DEFAULT '0',
  `priority` smallint(6) NOT NULL DEFAULT '30',
  `severity` smallint(6) NOT NULL DEFAULT '50',
  `reproducibility` smallint(6) NOT NULL DEFAULT '10',
  `status` smallint(6) NOT NULL DEFAULT '10',
  `resolution` smallint(6) NOT NULL DEFAULT '10',
  `projection` smallint(6) NOT NULL DEFAULT '10',
  `category` varchar(64) NOT NULL DEFAULT '',
  `date_submitted` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `last_updated` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `eta` smallint(6) NOT NULL DEFAULT '10',
  `bug_text_id` int(10) unsigned NOT NULL DEFAULT '0',
  `os` varchar(32) NOT NULL DEFAULT '',
  `os_build` varchar(32) NOT NULL DEFAULT '',
  `platform` varchar(32) NOT NULL DEFAULT '',
  `version` varchar(64) NOT NULL DEFAULT '',
  `fixed_in_version` varchar(64) NOT NULL DEFAULT '',
  `build` varchar(32) NOT NULL DEFAULT '',
  `profile_id` int(10) unsigned NOT NULL DEFAULT '0',
  `view_state` smallint(6) NOT NULL DEFAULT '10',
  `summary` varchar(128) NOT NULL DEFAULT '',
  `sponsorship_total` int(11) NOT NULL DEFAULT '0',
  `sticky` tinyint(4) NOT NULL DEFAULT '0',
  `target_version` varchar(64) NOT NULL DEFAULT '',
  PRIMARY KEY (`id`),
  KEY `idx_bug_sponsorship_total` (`sponsorship_total`),
  KEY `idx_bug_fixed_in_version` (`fixed_in_version`),
  KEY `idx_bug_status` (`status`),
  KEY `idx_project` (`project_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_table`
--

/*!40000 ALTER TABLE `mantis_bug_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_tag_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_tag_table`;
CREATE TABLE  `swgemu`.`mantis_bug_tag_table` (
  `bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  `tag_id` int(10) unsigned NOT NULL DEFAULT '0',
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `date_attached` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  PRIMARY KEY (`bug_id`,`tag_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_tag_table`
--

/*!40000 ALTER TABLE `mantis_bug_tag_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_tag_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_tag_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bug_text_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bug_text_table`;
CREATE TABLE  `swgemu`.`mantis_bug_text_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `description` longtext NOT NULL,
  `steps_to_reproduce` longtext NOT NULL,
  `additional_information` longtext NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bug_text_table`
--

/*!40000 ALTER TABLE `mantis_bug_text_table` DISABLE KEYS */;
LOCK TABLES `mantis_bug_text_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bug_text_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bugnote_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bugnote_table`;
CREATE TABLE  `swgemu`.`mantis_bugnote_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `bug_id` int(10) unsigned NOT NULL DEFAULT '0',
  `reporter_id` int(10) unsigned NOT NULL DEFAULT '0',
  `bugnote_text_id` int(10) unsigned NOT NULL DEFAULT '0',
  `view_state` smallint(6) NOT NULL DEFAULT '10',
  `date_submitted` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `last_modified` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `note_type` int(11) DEFAULT '0',
  `note_attr` varchar(250) DEFAULT '',
  `time_tracking` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `idx_bug` (`bug_id`),
  KEY `idx_last_mod` (`last_modified`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bugnote_table`
--

/*!40000 ALTER TABLE `mantis_bugnote_table` DISABLE KEYS */;
LOCK TABLES `mantis_bugnote_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bugnote_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_bugnote_text_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_bugnote_text_table`;
CREATE TABLE  `swgemu`.`mantis_bugnote_text_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `note` longtext NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_bugnote_text_table`
--

/*!40000 ALTER TABLE `mantis_bugnote_text_table` DISABLE KEYS */;
LOCK TABLES `mantis_bugnote_text_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_bugnote_text_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_config_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_config_table`;
CREATE TABLE  `swgemu`.`mantis_config_table` (
  `config_id` varchar(64) NOT NULL,
  `project_id` int(11) NOT NULL DEFAULT '0',
  `user_id` int(11) NOT NULL DEFAULT '0',
  `access_reqd` int(11) DEFAULT '0',
  `type` int(11) DEFAULT '90',
  `value` longtext NOT NULL,
  PRIMARY KEY (`config_id`,`project_id`,`user_id`),
  KEY `idx_config` (`config_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_config_table`
--

/*!40000 ALTER TABLE `mantis_config_table` DISABLE KEYS */;
LOCK TABLES `mantis_config_table` WRITE;
INSERT INTO `swgemu`.`mantis_config_table` VALUES  ('database_version',0,0,90,1,'63');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_config_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_custom_field_project_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_custom_field_project_table`;
CREATE TABLE  `swgemu`.`mantis_custom_field_project_table` (
  `field_id` int(11) NOT NULL DEFAULT '0',
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `sequence` smallint(6) NOT NULL DEFAULT '0',
  PRIMARY KEY (`field_id`,`project_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_custom_field_project_table`
--

/*!40000 ALTER TABLE `mantis_custom_field_project_table` DISABLE KEYS */;
LOCK TABLES `mantis_custom_field_project_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_custom_field_project_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_custom_field_string_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_custom_field_string_table`;
CREATE TABLE  `swgemu`.`mantis_custom_field_string_table` (
  `field_id` int(11) NOT NULL DEFAULT '0',
  `bug_id` int(11) NOT NULL DEFAULT '0',
  `value` varchar(255) NOT NULL DEFAULT '',
  PRIMARY KEY (`field_id`,`bug_id`),
  KEY `idx_custom_field_bug` (`bug_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_custom_field_string_table`
--

/*!40000 ALTER TABLE `mantis_custom_field_string_table` DISABLE KEYS */;
LOCK TABLES `mantis_custom_field_string_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_custom_field_string_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_custom_field_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_custom_field_table`;
CREATE TABLE  `swgemu`.`mantis_custom_field_table` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(64) NOT NULL DEFAULT '',
  `type` smallint(6) NOT NULL DEFAULT '0',
  `possible_values` varchar(255) NOT NULL DEFAULT '',
  `default_value` varchar(255) NOT NULL DEFAULT '',
  `valid_regexp` varchar(255) NOT NULL DEFAULT '',
  `access_level_r` smallint(6) NOT NULL DEFAULT '0',
  `access_level_rw` smallint(6) NOT NULL DEFAULT '0',
  `length_min` int(11) NOT NULL DEFAULT '0',
  `length_max` int(11) NOT NULL DEFAULT '0',
  `advanced` tinyint(4) NOT NULL DEFAULT '0',
  `require_report` tinyint(4) NOT NULL DEFAULT '0',
  `require_update` tinyint(4) NOT NULL DEFAULT '0',
  `display_report` tinyint(4) NOT NULL DEFAULT '1',
  `display_update` tinyint(4) NOT NULL DEFAULT '1',
  `require_resolved` tinyint(4) NOT NULL DEFAULT '0',
  `display_resolved` tinyint(4) NOT NULL DEFAULT '0',
  `display_closed` tinyint(4) NOT NULL DEFAULT '0',
  `require_closed` tinyint(4) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `idx_custom_field_name` (`name`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_custom_field_table`
--

/*!40000 ALTER TABLE `mantis_custom_field_table` DISABLE KEYS */;
LOCK TABLES `mantis_custom_field_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_custom_field_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_email_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_email_table`;
CREATE TABLE  `swgemu`.`mantis_email_table` (
  `email_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `email` varchar(64) NOT NULL DEFAULT '',
  `subject` varchar(250) NOT NULL DEFAULT '',
  `submitted` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `metadata` longtext NOT NULL,
  `body` longtext NOT NULL,
  PRIMARY KEY (`email_id`),
  KEY `idx_email_id` (`email_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_email_table`
--

/*!40000 ALTER TABLE `mantis_email_table` DISABLE KEYS */;
LOCK TABLES `mantis_email_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_email_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_filters_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_filters_table`;
CREATE TABLE  `swgemu`.`mantis_filters_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL DEFAULT '0',
  `project_id` int(11) NOT NULL DEFAULT '0',
  `is_public` tinyint(4) DEFAULT NULL,
  `name` varchar(64) NOT NULL DEFAULT '',
  `filter_string` longtext NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_filters_table`
--

/*!40000 ALTER TABLE `mantis_filters_table` DISABLE KEYS */;
LOCK TABLES `mantis_filters_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_filters_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_news_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_news_table`;
CREATE TABLE  `swgemu`.`mantis_news_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `poster_id` int(10) unsigned NOT NULL DEFAULT '0',
  `date_posted` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `last_modified` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `view_state` smallint(6) NOT NULL DEFAULT '10',
  `announcement` tinyint(4) NOT NULL DEFAULT '0',
  `headline` varchar(64) NOT NULL DEFAULT '',
  `body` longtext NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_news_table`
--

/*!40000 ALTER TABLE `mantis_news_table` DISABLE KEYS */;
LOCK TABLES `mantis_news_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_news_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_project_category_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_project_category_table`;
CREATE TABLE  `swgemu`.`mantis_project_category_table` (
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `category` varchar(64) NOT NULL DEFAULT '',
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`project_id`,`category`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_project_category_table`
--

/*!40000 ALTER TABLE `mantis_project_category_table` DISABLE KEYS */;
LOCK TABLES `mantis_project_category_table` WRITE;
INSERT INTO `swgemu`.`mantis_project_category_table` VALUES  (1,'Account/Billing',0),
 (1,'Sample Category 2',0);
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_project_category_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_project_file_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_project_file_table`;
CREATE TABLE  `swgemu`.`mantis_project_file_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `title` varchar(250) NOT NULL DEFAULT '',
  `description` varchar(250) NOT NULL DEFAULT '',
  `diskfile` varchar(250) NOT NULL DEFAULT '',
  `filename` varchar(250) NOT NULL DEFAULT '',
  `folder` varchar(250) NOT NULL DEFAULT '',
  `filesize` int(11) NOT NULL DEFAULT '0',
  `file_type` varchar(250) NOT NULL DEFAULT '',
  `date_added` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `content` longblob,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_project_file_table`
--

/*!40000 ALTER TABLE `mantis_project_file_table` DISABLE KEYS */;
LOCK TABLES `mantis_project_file_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_project_file_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_project_hierarchy_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_project_hierarchy_table`;
CREATE TABLE  `swgemu`.`mantis_project_hierarchy_table` (
  `child_id` int(10) unsigned NOT NULL,
  `parent_id` int(10) unsigned NOT NULL
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_project_hierarchy_table`
--

/*!40000 ALTER TABLE `mantis_project_hierarchy_table` DISABLE KEYS */;
LOCK TABLES `mantis_project_hierarchy_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_project_hierarchy_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_project_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_project_table`;
CREATE TABLE  `swgemu`.`mantis_project_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(128) NOT NULL DEFAULT '',
  `status` smallint(6) NOT NULL DEFAULT '10',
  `enabled` tinyint(4) NOT NULL DEFAULT '1',
  `view_state` smallint(6) NOT NULL DEFAULT '10',
  `access_min` smallint(6) NOT NULL DEFAULT '10',
  `file_path` varchar(250) NOT NULL DEFAULT '',
  `description` longtext NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_project_name` (`name`),
  KEY `idx_project_id` (`id`),
  KEY `idx_project_view` (`view_state`)
) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_project_table`
--

/*!40000 ALTER TABLE `mantis_project_table` DISABLE KEYS */;
LOCK TABLES `mantis_project_table` WRITE;
INSERT INTO `swgemu`.`mantis_project_table` VALUES  (1,'SWGEmu',10,1,10,10,'','The Swgemu project');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_project_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_project_user_list_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_project_user_list_table`;
CREATE TABLE  `swgemu`.`mantis_project_user_list_table` (
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `access_level` smallint(6) NOT NULL DEFAULT '10',
  PRIMARY KEY (`project_id`,`user_id`),
  KEY `idx_project_user` (`user_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_project_user_list_table`
--

/*!40000 ALTER TABLE `mantis_project_user_list_table` DISABLE KEYS */;
LOCK TABLES `mantis_project_user_list_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_project_user_list_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_project_version_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_project_version_table`;
CREATE TABLE  `swgemu`.`mantis_project_version_table` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `version` varchar(64) NOT NULL DEFAULT '',
  `date_order` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `description` longtext NOT NULL,
  `released` tinyint(4) NOT NULL DEFAULT '1',
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_project_version` (`project_id`,`version`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_project_version_table`
--

/*!40000 ALTER TABLE `mantis_project_version_table` DISABLE KEYS */;
LOCK TABLES `mantis_project_version_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_project_version_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_sponsorship_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_sponsorship_table`;
CREATE TABLE  `swgemu`.`mantis_sponsorship_table` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `bug_id` int(11) NOT NULL DEFAULT '0',
  `user_id` int(11) NOT NULL DEFAULT '0',
  `amount` int(11) NOT NULL DEFAULT '0',
  `logo` varchar(128) NOT NULL DEFAULT '',
  `url` varchar(128) NOT NULL DEFAULT '',
  `paid` tinyint(4) NOT NULL DEFAULT '0',
  `date_submitted` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `last_updated` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  PRIMARY KEY (`id`),
  KEY `idx_sponsorship_bug_id` (`bug_id`),
  KEY `idx_sponsorship_user_id` (`user_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_sponsorship_table`
--

/*!40000 ALTER TABLE `mantis_sponsorship_table` DISABLE KEYS */;
LOCK TABLES `mantis_sponsorship_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_sponsorship_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_tag_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_tag_table`;
CREATE TABLE  `swgemu`.`mantis_tag_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `name` varchar(100) NOT NULL DEFAULT '',
  `description` longtext NOT NULL,
  `date_created` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `date_updated` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  PRIMARY KEY (`id`,`name`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_tag_table`
--

/*!40000 ALTER TABLE `mantis_tag_table` DISABLE KEYS */;
LOCK TABLES `mantis_tag_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_tag_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_tokens_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_tokens_table`;
CREATE TABLE  `swgemu`.`mantis_tokens_table` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `owner` int(11) NOT NULL,
  `type` int(11) NOT NULL,
  `timestamp` datetime NOT NULL,
  `expiry` datetime DEFAULT NULL,
  `value` longtext NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_typeowner` (`type`,`owner`)
) ENGINE=MyISAM AUTO_INCREMENT=6 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_tokens_table`
--

/*!40000 ALTER TABLE `mantis_tokens_table` DISABLE KEYS */;
LOCK TABLES `mantis_tokens_table` WRITE;
INSERT INTO `swgemu`.`mantis_tokens_table` VALUES  (3,1,1,'2010-11-22 23:53:11','2010-11-23 00:53:11','a:40:{s:8:\"_version\";s:2:\"v8\";s:10:\"_view_type\";s:6:\"simple\";s:13:\"show_category\";a:1:{i:0;s:1:\"0\";}s:13:\"show_severity\";a:1:{i:0;i:0;}s:11:\"show_status\";a:1:{i:0;i:0;}s:8:\"per_page\";i:50;s:17:\"highlight_changed\";i:6;s:11:\"reporter_id\";a:1:{i:0;i:0;}s:10:\"handler_id\";a:1:{i:0;i:0;}s:10:\"project_id\";a:1:{i:0;i:-3;}s:4:\"sort\";s:12:\"last_updated\";s:3:\"dir\";s:4:\"DESC\";s:11:\"start_month\";i:11;s:9:\"start_day\";i:1;s:10:\"start_year\";i:2010;s:9:\"end_month\";i:11;s:7:\"end_day\";i:22;s:8:\"end_year\";i:2010;s:6:\"search\";s:0:\"\";s:11:\"hide_status\";a:1:{i:0;i:-2;}s:16:\"and_not_assigned\";b:0;s:15:\"show_resolution\";a:1:{i:0;i:0;}s:10:\"show_build\";a:1:{i:0;s:1:\"0\";}s:12:\"show_version\";a:1:{i:0;s:1:\"0\";}s:17:\"do_filter_by_date\";b:0;s:16:\"fixed_in_version\";a:1:{i:0;s:1:\"0\";}s:14:\"target_version\";a:1:{i:0;s:1:\"0\";}s:13:\"show_priority\";a:1:{i:0;i:0;}s:12:\"user_monitor\";a:1:{i:0;i:0;}s:10:\"view_state\";i:0;s:13:\"custom_fields\";a:0:{}s:13:\"sticky_issues\";s:3:\"off\";s:17:\"relationship_type\";i:-1;s:16:\"relationship_bug\";i:0;s:12:\"show_profile\";a:1:{i:0;i:0;}s:8:\"platform\";a:1:{i:0;i:0;}s:2:\"os\";a:1:{i:0;i:0;}s:8:\"os_build\";a:1:{i:0;i:0;}s:10:\"tag_string\";s:0:\"\";s:10:\"tag_select\";i:0;}'),
 (4,1,3,'2010-11-22 23:53:16','2010-11-24 00:09:26','1'),
 (5,1,4,'2010-11-23 00:12:47','2010-11-23 00:18:35','1');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_tokens_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_user_pref_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_user_pref_table`;
CREATE TABLE  `swgemu`.`mantis_user_pref_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `project_id` int(10) unsigned NOT NULL DEFAULT '0',
  `default_profile` int(10) unsigned NOT NULL DEFAULT '0',
  `default_project` int(10) unsigned NOT NULL DEFAULT '0',
  `advanced_report` tinyint(4) NOT NULL DEFAULT '0',
  `advanced_view` tinyint(4) NOT NULL DEFAULT '0',
  `advanced_update` tinyint(4) NOT NULL DEFAULT '0',
  `refresh_delay` int(11) NOT NULL DEFAULT '0',
  `redirect_delay` tinyint(4) NOT NULL DEFAULT '0',
  `bugnote_order` varchar(4) NOT NULL DEFAULT 'ASC',
  `email_on_new` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_assigned` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_feedback` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_resolved` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_closed` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_reopened` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_bugnote` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_status` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_priority` tinyint(4) NOT NULL DEFAULT '0',
  `email_on_priority_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_status_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_bugnote_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_reopened_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_closed_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_resolved_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_feedback_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_assigned_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_on_new_min_severity` smallint(6) NOT NULL DEFAULT '10',
  `email_bugnote_limit` smallint(6) NOT NULL DEFAULT '0',
  `language` varchar(32) NOT NULL DEFAULT 'english',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_user_pref_table`
--

/*!40000 ALTER TABLE `mantis_user_pref_table` DISABLE KEYS */;
LOCK TABLES `mantis_user_pref_table` WRITE;
INSERT INTO `swgemu`.`mantis_user_pref_table` VALUES  (1,1,0,0,1,0,0,0,30,2,'ASC',1,1,1,1,1,1,1,0,0,0,0,0,0,0,0,0,0,0,0,'english');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_user_pref_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_user_print_pref_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_user_print_pref_table`;
CREATE TABLE  `swgemu`.`mantis_user_print_pref_table` (
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `print_pref` varchar(64) NOT NULL,
  PRIMARY KEY (`user_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_user_print_pref_table`
--

/*!40000 ALTER TABLE `mantis_user_print_pref_table` DISABLE KEYS */;
LOCK TABLES `mantis_user_print_pref_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_user_print_pref_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_user_profile_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_user_profile_table`;
CREATE TABLE  `swgemu`.`mantis_user_profile_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(10) unsigned NOT NULL DEFAULT '0',
  `platform` varchar(32) NOT NULL DEFAULT '',
  `os` varchar(32) NOT NULL DEFAULT '',
  `os_build` varchar(32) NOT NULL DEFAULT '',
  `description` longtext NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_user_profile_table`
--

/*!40000 ALTER TABLE `mantis_user_profile_table` DISABLE KEYS */;
LOCK TABLES `mantis_user_profile_table` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_user_profile_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mantis_user_table`
--

DROP TABLE IF EXISTS `swgemu`.`mantis_user_table`;
CREATE TABLE  `swgemu`.`mantis_user_table` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(32) NOT NULL DEFAULT '',
  `realname` varchar(64) NOT NULL DEFAULT '',
  `email` varchar(64) NOT NULL DEFAULT '',
  `password` varchar(32) NOT NULL DEFAULT '',
  `date_created` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `last_visit` datetime NOT NULL DEFAULT '1970-01-01 00:00:01',
  `enabled` tinyint(4) NOT NULL DEFAULT '1',
  `protected` tinyint(4) NOT NULL DEFAULT '0',
  `access_level` smallint(6) NOT NULL DEFAULT '10',
  `login_count` int(11) NOT NULL DEFAULT '0',
  `lost_password_request_count` smallint(6) NOT NULL DEFAULT '0',
  `failed_login_count` smallint(6) NOT NULL DEFAULT '0',
  `cookie_string` varchar(64) NOT NULL DEFAULT '',
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_user_cookie_string` (`cookie_string`),
  UNIQUE KEY `idx_user_username` (`username`),
  KEY `idx_enable` (`enabled`),
  KEY `idx_access` (`access_level`)
) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mantis_user_table`
--

/*!40000 ALTER TABLE `mantis_user_table` DISABLE KEYS */;
LOCK TABLES `mantis_user_table` WRITE;
INSERT INTO `swgemu`.`mantis_user_table` VALUES  (1,'administrator','','root@localhost','7c6afe50f993ce148d2bdbca6b831d47','2010-10-18 00:27:23','2010-11-23 00:13:35',1,0,90,6,0,0,'6b1a815f8bfa1fdc934f284a5c10f712d57dd1a96afb0f3ff9300ae5aefe4829');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mantis_user_table` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mission_manager_hunt_types`
--

DROP TABLE IF EXISTS `swgemu`.`mission_manager_hunt_types`;
CREATE TABLE  `swgemu`.`mission_manager_hunt_types` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `zoneid` int(11) NOT NULL,
  `file1` varchar(100) NOT NULL,
  `file2` varchar(100) DEFAULT NULL,
  `level` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;

--
-- Dumping data for table `swgemu`.`mission_manager_hunt_types`
--

/*!40000 ALTER TABLE `mission_manager_hunt_types` DISABLE KEYS */;
LOCK TABLES `mission_manager_hunt_types` WRITE;
INSERT INTO `swgemu`.`mission_manager_hunt_types` VALUES  (1,5,'object/mobile/capper_spineflap.iff','object/mobile/capper_spineflap_hue.iff',1);
UNLOCK TABLES;
/*!40000 ALTER TABLE `mission_manager_hunt_types` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mission_manager_informants`
--

DROP TABLE IF EXISTS `swgemu`.`mission_manager_informants`;
CREATE TABLE  `swgemu`.`mission_manager_informants` (
  `id` smallint(6) NOT NULL AUTO_INCREMENT,
  `planet` smallint(6) NOT NULL DEFAULT '0',
  `cell` bigint(20) NOT NULL DEFAULT '0',
  `X` double NOT NULL DEFAULT '0',
  `Y` double NOT NULL DEFAULT '0',
  `Z` double NOT NULL DEFAULT '0',
  `oY` double NOT NULL DEFAULT '0',
  `oW` double NOT NULL DEFAULT '0',
  `level` smallint(6) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM AUTO_INCREMENT=168 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mission_manager_informants`
--

/*!40000 ALTER TABLE `mission_manager_informants` DISABLE KEYS */;
LOCK TABLES `mission_manager_informants` WRITE;
INSERT INTO `swgemu`.`mission_manager_informants` VALUES  (1,0,0,-5559,-6220,23.4,0.723214,0.690624,2),
 (2,0,0,6871,-5752,315,0.933756,-0.357911,2),
 (3,8,1154123,0.2,8.6,1,0,1,2),
 (4,8,1134569,-31.6,18.1,0,0,1,2),
 (5,8,1076948,8.6,-13,7,0,1,2),
 (6,7,0,265,-2974,0,0,1,2),
 (7,7,0,255,-3024,0,0,1,2),
 (8,7,0,682,-3219,14,0,1,2),
 (9,7,0,4529,5371,0,0,1,2),
 (10,6,0,5102,5654,0,0,1,2),
 (11,5,0,4721,-4614,4.2,0.99436,0.106053,2),
 (12,5,0,4999,6822,-192,0,1,2),
 (13,5,64,-4.59578,7.93328,-0.894993,0.766776,0.641915,2),
 (14,5,0,5009,6652,-192,-0.363718,0.931509,2),
 (15,5,0,5277,6560,-192,0.128858,0.991663,2),
 (16,2,0,-6239,940,0,0,1,2),
 (17,2,0,-68,-1565,0,0,1,2),
 (18,0,0,6775,-5487,315,0.898235,0.439515,1),
 (19,0,0,6876,-5466,330,0.749383,-0.662136,1),
 (20,8,0,-2879,2555,0,0,1,1),
 (21,8,0,-5284,2676,0,0,1,1),
 (22,8,0,-5205,-6503,0,0,1,1),
 (23,8,0,-685,-6731,0,0,1,1),
 (24,8,0,-703,-6734,0,0,1,1),
 (25,7,0,147,-2812,0,0,1,1),
 (26,7,0,203,-2979,0,0,1,1),
 (27,7,0,258,-3008,0,0,1,1),
 (28,7,0,4542,5329,0,0,1,1),
 (29,5,0,5332,-1568,327,3915871,0.401474,1),
 (30,5,0,4980,-1489,360,0.920954,-0.389672,1),
 (31,5,0,4923,-1411,360,0.934099,-0.357013,1),
 (32,5,0,4757,-1358,330,0,1,1),
 (33,5,0,4688,-1342,330,0.99812,0.0612889,1),
 (34,5,0,-5548,-13,-150,0.937143,-0.348946,1),
 (35,5,0,-5476,-76,-150,-0.558149,0.829741,1),
 (36,5,0,4638,-4643,4.37564,-0.437979,0.898985,1),
 (37,5,111,-2.07012,5.66253,-0.894992,-0.283362,0.959013,1),
 (38,5,0,1279,2858,13,-0.336607,0.941645,1),
 (39,5,0,5410,6672,-192,0.883243,-0.468916,1),
 (40,5,0,5075,6784,-192,0,1,1),
 (41,5,0,5261,6793,-192,0.816228,0.57773,1),
 (42,5,0,5081,6591,-192,-0.366442,0.930441,1),
 (43,4,0,369,5087,0,0,1,1),
 (44,4,0,540,5072,0,0,1,1),
 (45,2,0,590,3091,0,0,1,1),
 (46,2,0,598,3025,0,0,1,1),
 (47,0,0,-29,-4818,28,0,1,0),
 (48,0,0,-86,-4829,28,-0.433868,0.900976,0),
 (49,0,0,-171,-4443,28,-0.638829,0.769349,0),
 (50,0,0,-172,-4410,28,0.981533,-0.191295,0),
 (51,0,0,-212,-4465,28,0,1,0),
 (52,0,0,-250,-4430,28,0.932466,0.361257,0),
 (53,0,0,-428,-4751,28,0.971669,-0.236345,0),
 (54,0,0,-477,-4553,0,0,1,0),
 (55,0,0,-566,-4361,0,0,1,0),
 (56,0,0,-508,-4367,0,0,1,0),
 (57,0,0,-359,-4210,0,0,1,0),
 (58,0,0,-293,-4251,0,0,1,0),
 (59,0,0,-184,-4342,0,0,1,0),
 (60,0,0,6687,-5594,0,0,1,0),
 (61,0,0,6733,-5609,0,0,1,0),
 (62,0,0,6832,-5545,0,0,1,0),
 (63,0,0,6901,-5606,0,0,1,0),
 (64,0,3375357,16.2,23.1,0,0,1,0),
 (65,0,0,3100,5224,0,0,1,0),
 (66,0,0,3123,5188,0,0,1,0),
 (67,0,0,3144,5148,0,0,1,0),
 (68,0,0,3165,5077,0,0,1,0),
 (69,0,0,3078,5014,0,0,1,0),
 (70,0,0,3210,5440,0,0,1,0),
 (71,0,0,3311,5386,0,0,1,0),
 (72,0,0,3293,5401,0,0,1,0),
 (73,0,0,3297,5514,0,0,1,0),
 (74,0,0,-3563,3138,0,0,1,0),
 (75,0,0,-3571,3176,0,0,1,0),
 (76,0,0,-3574,3154,0,0,1,0),
 (77,0,0,-3604,3172,0,0,1,0),
 (78,0,0,-3665,3139,0,0,1,0),
 (79,0,0,-3375,3281,0,0,1,0),
 (80,0,0,-3358,3307,0,0,1,0),
 (81,0,0,-3315,3234,0,0,1,0),
 (82,0,0,-3386,3184,0,0,1,0),
 (83,0,0,-3444,3231,0,0,1,0),
 (84,0,0,-3458,3165,0,0,1,0),
 (85,0,0,-3416,3078,0,0,1,0),
 (86,0,0,-3401,3034,0,0,1,0),
 (87,0,0,-3124,2808,0,0,1,0),
 (88,0,0,-3128,3008,0,0,1,0),
 (89,0,0,-5024,-2345,0,0,1,0),
 (90,0,0,-5136,-2294,0,0,1,0),
 (91,0,0,-5587,-2809,0,0,1,0),
 (92,0,0,-5486,-2781,0,0,1,0),
 (93,0,0,-5504,-2699,0,0,1,0),
 (94,0,0,-5539,-2667,0,0,1,0),
 (95,0,0,-5592,-2684,0,0,1,0),
 (96,0,0,-5450,-2630,0,0,1,0),
 (97,0,0,-5308,-2512,0,0,1,0),
 (98,0,0,-5097,-2344,0,0,1,0),
 (99,8,0,1266,3184,0,0,1,0),
 (100,8,0,1727,3093,0,0,1,0),
 (101,8,0,3775,2371,0,0,1,0),
 (102,8,0,-2804,2237,0,0,1,0),
 (103,8,0,-2836,2275,0,0,1,0),
 (104,8,0,-2935,2393,0,0,1,0),
 (105,8,0,-1449,-3558,0,0,1,0),
 (106,8,0,-1450,-3566,0,0,1,0),
 (107,8,0,-1332,-3700,0,0,1,0),
 (108,8,0,-1053,-3726,0,0,1,0),
 (109,8,0,-1023,-3677,0,0,1,0),
 (110,8,0,-1220,-3560,0,0,1,0),
 (111,8,0,-5296,2654,0,0,1,0),
 (112,8,0,-5216,-6563,0,0,1,0),
 (113,8,0,3447,-4850,0,0,1,0),
 (114,8,0,3253,-4923,0,0,1,0),
 (115,8,0,3488.2,-4783.6,0,0,1,0),
 (116,7,0,342,-2896,0,0,1,0),
 (117,7,0,408,-2867,0,0,1,0),
 (118,7,0,434,-2821,0,0,1,0),
 (119,7,0,286,-3101,0,0,1,0),
 (120,7,0,411,-3056,0,0,1,0),
 (121,7,0,568,-3173,0,0,1,0),
 (122,7,0,555,-2958,0,0,1,0),
 (123,7,0,683,-2898,0,0,1,0),
 (124,7,0,653,-2850,0,0,1,0),
 (125,7,0,4519,5191,0,0,1,0),
 (126,7,0,4530,5094,0,0,1,0),
 (127,7,0,4347,5056,0,0,1,0),
 (128,7,0,4353,5196,0,0,1,0),
 (129,7,0,4290,5202,0,0,1,0),
 (130,7,0,4277,5140,0,0,1,0),
 (131,7,0,4224,5117,0,0,1,0),
 (132,7,0,4214,5140,0,0,1,0),
 (133,6,0,-5331,-2233,0,0,1,0),
 (134,6,0,-5127,-2266,0,0,1,0),
 (135,6,0,-5120,-2269,0,0,1,0),
 (136,6,0,5401,5857,0,0,1,0),
 (137,5,0,4700,-1406,330,0.921637,0.388053,0),
 (138,5,0,4652,-4749,3.75,0.768026,0.640418,0),
 (139,5,0,4744,-4847,3.75,0.965644,-0.25987,0),
 (140,5,0,4825,-4829,3.75,0.992233,-0.124392,0),
 (141,5,0,4958,-4854,3.75,0.988339,0.152273,0),
 (142,5,0,4976,-4920,3.75,0.965762,-0.25943,0),
 (143,5,0,4971,-4941,3.75,0.725749,-0.68796,0),
 (144,5,0,4909,-4975,3.75,0,1,0),
 (145,5,0,4679,-4923,3.75,0.555121,0.831769,0),
 (146,5,0,4838,-4877,3.75,0.751636,0.336632,0),
 (147,5,0,4810,-4627,4.17,0.481402,0.8765,0),
 (148,5,0,4773,-4937,4.39475,0.94185,0.336033,0),
 (149,5,0,-4833,4134,6,0.825485,-0.564424,0),
 (150,5,0,-4892,4216,6,-0.658527,0.752557,0),
 (151,5,0,-4962,4259,6,-0.444864,0.895598,0),
 (152,5,0,-5100,4146,6,0.291311,0.956628,0),
 (153,5,0,-5455,4277,6,0.933131,-0.359536,0),
 (154,5,0,-5469,4173,6,0.999249,-0.0387536,0),
 (155,5,0,-5436,4133,6,0.654272,0.756259,0),
 (156,5,0,-5369,4178,6,0.978084,-0.208209,0),
 (157,5,0,-5477,4089,6,0.933523,-0.358517,0),
 (158,5,0,2030,2591,12,0.97953,0.201297,0),
 (159,5,0,1959,2577,12,1,0,0),
 (160,5,0,1818,2496,12,0,1,0),
 (161,5,0,1890,2527,12,0.801268,-0.598306,0),
 (162,5,0,1926,2757,12,-0.496555,0.868005,0),
 (163,5,0,1835,2633,12,0,1,0),
 (164,5,0,1847,2573,12,0.789138,-0.614215,0),
 (165,5,0,1347,2671,13,0.909559,0.415574,0),
 (166,5,0,5042,6736,-183.338,0.936155,0.351588,0),
 (167,5,0,5199,6546,-192,-0.454399,0.890799,0);
UNLOCK TABLES;
/*!40000 ALTER TABLE `mission_manager_informants` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mission_manager_npcs`
--

DROP TABLE IF EXISTS `swgemu`.`mission_manager_npcs`;
CREATE TABLE  `swgemu`.`mission_manager_npcs` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `zoneid` int(11) DEFAULT NULL,
  `parentid` bigint(20) DEFAULT '0',
  `file` varchar(200) DEFAULT NULL,
  `oX` float DEFAULT '0',
  `oY` float DEFAULT '0',
  `oZ` float DEFAULT '0',
  `oW` float DEFAULT '1',
  `x` float DEFAULT NULL,
  `z` float DEFAULT NULL,
  `y` float DEFAULT NULL,
  `level` int(11) DEFAULT '10',
  `mood_animation` varchar(45) DEFAULT NULL,
  `creature_bitmask` int(10) unsigned DEFAULT '0',
  PRIMARY KEY (`id`),
  UNIQUE KEY `idworldserverspawns_UNIQUE` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mission_manager_npcs`
--

/*!40000 ALTER TABLE `mission_manager_npcs` DISABLE KEYS */;
LOCK TABLES `mission_manager_npcs` WRITE;
INSERT INTO `swgemu`.`mission_manager_npcs` VALUES  (1,5,0,'object/mobile/dressed_commoner_fat_human_male_01.iff',0,0,0,1,-4854,6,4131,15,'neutral',264),
 (2,5,0,'object/mobile/dressed_commoner_fat_human_male_01.iff',0,0,0,1,-4858,6,4131,15,'neutral',264);
UNLOCK TABLES;
/*!40000 ALTER TABLE `mission_manager_npcs` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mission_manager_recon_locs`
--

DROP TABLE IF EXISTS `swgemu`.`mission_manager_recon_locs`;
CREATE TABLE  `swgemu`.`mission_manager_recon_locs` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `zoneid` tinyint(4) NOT NULL,
  `template_file` varchar(200) NOT NULL,
  `template_type` int(255) NOT NULL,
  `oX` float NOT NULL,
  `oY` float NOT NULL,
  `oZ` float NOT NULL,
  `oW` float NOT NULL,
  `X` float NOT NULL,
  `Z` float NOT NULL,
  `Y` float NOT NULL,
  PRIMARY KEY (`id`),
  KEY `zone_id` (`zoneid`),
  FULLTEXT KEY `file_ix` (`template_file`)
) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mission_manager_recon_locs`
--

/*!40000 ALTER TABLE `mission_manager_recon_locs` DISABLE KEYS */;
LOCK TABLES `mission_manager_recon_locs` WRITE;
INSERT INTO `swgemu`.`mission_manager_recon_locs` VALUES  (1,5,'object/tangible/lair/cu_pa/lair_cu_pa.iff',8203,0,-0.401868,0,0.915698,-4934,6,4114);
UNLOCK TABLES;
/*!40000 ALTER TABLE `mission_manager_recon_locs` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mission_manager_spawn_bounty`
--

DROP TABLE IF EXISTS `swgemu`.`mission_manager_spawn_bounty`;
CREATE TABLE  `swgemu`.`mission_manager_spawn_bounty` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `file` varchar(250) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;

--
-- Dumping data for table `swgemu`.`mission_manager_spawn_bounty`
--

/*!40000 ALTER TABLE `mission_manager_spawn_bounty` DISABLE KEYS */;
LOCK TABLES `mission_manager_spawn_bounty` WRITE;
INSERT INTO `swgemu`.`mission_manager_spawn_bounty` VALUES  (1,'object/mobile/dressed_criminal_thug_human_male_01.iff');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mission_manager_spawn_bounty` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`mission_manager_spawn_lairs`
--

DROP TABLE IF EXISTS `swgemu`.`mission_manager_spawn_lairs`;
CREATE TABLE  `swgemu`.`mission_manager_spawn_lairs` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `template` varchar(250) DEFAULT NULL,
  `planets` varchar(45) DEFAULT '-1',
  `level_range` varchar(45) DEFAULT '5-10',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`mission_manager_spawn_lairs`
--

/*!40000 ALTER TABLE `mission_manager_spawn_lairs` DISABLE KEYS */;
LOCK TABLES `mission_manager_spawn_lairs` WRITE;
INSERT INTO `swgemu`.`mission_manager_spawn_lairs` VALUES  (2,'object/tangible/lair/cu_pa/lair_cu_pa.iff','-1','5-10');
UNLOCK TABLES;
/*!40000 ALTER TABLE `mission_manager_spawn_lairs` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`no_build_zones`
--

DROP TABLE IF EXISTS `swgemu`.`no_build_zones`;
CREATE TABLE  `swgemu`.`no_build_zones` (
  `nbz_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `planet_id` int(11) NOT NULL DEFAULT '0',
  `zone_name` char(255) DEFAULT 'region_name',
  `zone_file` char(255) DEFAULT 'region_file',
  `zone_type` char(255) DEFAULT NULL,
  `x` float NOT NULL DEFAULT '0',
  `z` float NOT NULL DEFAULT '0',
  `radius` float NOT NULL DEFAULT '0',
  PRIMARY KEY (`nbz_id`)
) ENGINE=InnoDB AUTO_INCREMENT=182 DEFAULT CHARSET=utf8;

--
-- Dumping data for table `swgemu`.`no_build_zones`
--

/*!40000 ALTER TABLE `no_build_zones` DISABLE KEYS */;
LOCK TABLES `no_build_zones` WRITE;
INSERT INTO `swgemu`.`no_build_zones` VALUES  (1,0,'coronet','corellia_region_names','city',-178,-4504,1181),
 (2,0,'tyrena','corellia_region_names','city',-5140,-2450,900),
 (3,0,'bela_vista','corellia_region_names','city',6766,-5692,970),
 (4,0,'kor_vella','corellia_region_names','city',-3420,3146,1220),
 (5,0,'doaba_guerfel','corellia_region_names','city',3274,5582,925),
 (6,0,'vreni_island','corellia_region_names','city',-5538,-6176,820),
 (7,0,'corellia_badge','corsec_base','poi_badge',5291,1494,400),
 (8,0,'corellia_badge','grand_theater','poi_badge',-5418,-6248,350),
 (9,0,'corellia_badge','crystal_fountain','poi_badge',6767,-5617,360),
 (10,0,'corellia_badge','agrilat_swamp','poi_badge',1084,4176,350),
 (11,0,'corellia_badge','rebel_hideout','poi_badge',-6530,5967,400),
 (12,0,'hideout','corellia','poi',-6584,5915,300),
 (13,0,'corsecbase','corellia','poi',5291,1494,300),
 (14,0,'grandtheater','corellia','poi',-5421,-6212,300),
 (15,0,'crystalfountain','corellia','poi',6760,-5617,300),
 (16,0,'agrilat','corellia','poi',1402,3802,300),
 (17,0,'drall','corellia','poi',1042,4193,300),
 (18,0,'nyax','corellia','poi',1414,-317,300),
 (19,0,'stronghold','corellia','poi',4651,-5617,1000),
 (20,0,'afarathu','corellia','poi',-2483,2907,300),
 (21,0,'racingagrilat','corellia','poi',1859,4642,300),
 (22,1,'an_outpost','dantooine_region_names','city',-640,2486,735),
 (23,1,'an_outpost','dantooine_region_names','city',1588,-6399,735),
 (24,1,'an_imperial_outpost','dantooine_region_names','city',-4224,-2400,850),
 (25,1,'dantooine_badge','dantari_village','poi_badge',-3862,-5706,350),
 (26,1,'dantooine_badge','dantari_rock_village','poi_badge',-7156,-883,350),
 (27,1,'dantooine_badge','ab_rebel_base','poi_badge',-6836,5520,325),
 (28,1,'dantooine_badge','jedi_temple','poi_badge',4195,5203,325),
 (29,1,'dantari1','dantooine','poi',-3929,-5632,300),
 (30,1,'dantari2','dantooine','poi',-7144,-1053,300),
 (31,1,'dantari3','dantooine','poi',5655,-589,300),
 (32,1,'abandoned','dantooine','poi',-6858,5725,300),
 (33,1,'jeditemple','dantooine','poi',4258,5374,300),
 (34,1,'cystalhunter','dantooine','poi',-6259,7336,300),
 (35,1,'janta','dantooine','poi',6994,-4110,300),
 (37,1,'mokk','dantooine','poi',-7258,-3320,300),
 (38,1,'kunga','dantooine','poi',-368,-240,300),
 (39,1,'warren','dantooine','poi',-580,-3763,1000),
 (40,2,'trade_outpost','dathomir_region_names','outpost',599,3046,410),
 (41,2,'science_outpost','dathomir_region_names','outpost',-85,-1600,425),
 (42,2,'dathomir_badge','imp_prison','poi_badge',-6304,753,400),
 (43,2,'dathomir_badge','tarpits','poi_badge',652,-4888,350),
 (44,2,'dathomir_badge','lesser_sarlacc','poi_badge',-2101,3165,350),
 (45,2,'dathomir_badge','escape_pod','poi_badge',-4427,586,325),
 (46,2,'dathomir_badge','lesser_misty_fall','poi_badge',3558,1554,325),
 (47,2,'dathomir_badge','downed_ship','poi_badge',5585,1903,350),
 (48,2,'dathomir_badge','great_misty_fall','poi_badge',3021,1289,325),
 (49,2,'a_imperial_outpost','dathomir_region_name','outpost',-6090,1010,350),
 (50,2,'prison','dathomir','poi',-6091,1010,1000),
 (51,2,'lessersarlacc','dathomir','poi',-2091,3177,300),
 (52,2,'dathpod','dathomir','poi',-4446,596,300),
 (53,2,'mistyfalls','dathomir','poi',3566,1560,300),
 (54,2,'tarpit','dathomir','poi',651,-4888,300),
 (55,2,'nightsister','dathomir','poi',-3946,-50,300),
 (56,2,'singing','dathomir','poi',678,4079,1000),
 (57,2,'nightvssing','dathomir','poi',-2450,1521,1000),
 (58,2,'nightspider','dathomir','poi',-1219,6262,300),
 (59,2,'slavecamp','dathomir','poi',2428,-1701,300),
 (60,3,'an_outpost','endor_region_names','outpost',-905,1584,430),
 (61,3,'an_outpost','endor_region_names','outpost',3221,-3471,400),
 (62,3,'endor_badge','ewok_tree_vill','poi_badge',4596,-2423,400),
 (63,3,'endor_badge','dulok_village','poi_badge',6051,-2477,400),
 (64,3,'endor_badge','ewok_lake_vill','poi_badge',-650,-5076,400),
 (65,3,'endor_badge','maruaders_stronghold','poi_badge',-4628,-2273,350),
 (66,3,'tree1','endor','poi',6,-5,300),
 (67,3,'tree2','endor','poi',4661,-2425,300),
 (68,3,'lake1','endor','poi',1578,-3271,300),
 (69,3,'lake2','endor','poi',-605,-4940,300),
 (70,3,'dulok1','endor','poi',5921,-2514,300),
 (71,3,'dulok2','endor','poi',-1287,2904,300),
 (72,3,'marauder','endor','poi',-4838,-2339,300),
 (73,3,'korga','endor','poi',2286,3459,300),
 (74,3,'orphan','endor','poi',-6853,679,300),
 (75,3,'jinda','endor','poi',-1695,-56,300),
 (76,4,'nyms_stronghold','lok_region_names','city',440,5029,915),
 (77,4,'an_imperial_outpost','lok_region_names','outpost',-1920,-3084,436),
 (78,4,'lok_badge','imp_outpost','poi_badge',-1814,-3086,350),
 (79,4,'lok_badge','mount_chaolt','poi_badge',3091,-4638,350),
 (80,4,'lok_badge','kimo_skeleton','poi_badge',4562,-1156,325),
 (81,4,'volcano','lok','poi',3091,-4638,300),
 (82,4,'lokimpoutpost','lok','poi',-1785,-3087,1000),
 (84,4,'kimogilaskel','lok','poi',4572,-1114,300),
 (85,4,'kimogilatown','lok','poi',-68,2650,300),
 (86,4,'canyoncosair','lok','poi',-3792,-3904,300),
 (87,4,'bloodrazor','lok','poi',3703,2274,300),
 (88,4,'droidcave','lok','poi',3364,-4923,300),
 (89,4,'greatmaze','lok','poi',3824,-465,300),
 (90,5,'theed','naboo_region_names','city',-5488,4380,1210),
 (91,5,'keren','naboo_region_names','city',1888,2700,1150),
 (92,5,'moenia','naboo_region_names','city',4836,-4830.5,877),
 (93,5,'deeja_peak','naboo_region_names','city',4686,-1375,820),
 (94,5,'kaadara','naboo_region_names','city',5288,6687,825),
 (95,5,'lake_retreat','naboo_region_name','city',-5488,-6,625),
 (96,5,'naboo_badge','theed_waterfall','poi_badge',-4628,4207,325),
 (97,5,'naboo_badge','peak_waterfall','poi_badge',5157,-1646,325),
 (98,5,'naboo_badge','amidala_beach','poi_badge',-5828,-93,350),
 (99,5,'naboo_badge','gungan_place','poi_badge',-2066,-5423,350),
 (100,5,'gungan','naboo','poi',-2104,-5408,300),
 (101,5,'theedfalls','naboo','poi',-4627,4207,300),
 (102,5,'deejafalls','naboo','poi',5174,-1550,300),
 (103,5,'amidalasbeach','naboo','poi',-5828,-93,300),
 (104,5,'impvsgun','naboo','poi',4825,-3820,1000),
 (105,5,'mordran','naboo','poi',-1952,-5279,300),
 (106,5,'weaponfacility','naboo','poi',-6456,-3235,1000),
 (107,5,'narglatch','naboo','poi',5864,-4681,300),
 (108,5,'mauler','naboo','poi',2963,1109,300),
 (109,5,'racingkeren','naboo','poi',1396,2686,300),
 (110,6,'narmle','rori_region_names','city',-5140,-2368,850),
 (111,6,'restuss','rori_region_names','city',5318,5680,925),
 (112,6,'a_rebel_outpost','rori_region_names','outpost',3677,-6447,380),
 (113,6,'rori_badge','hyperdrive_fac','poi_badge',-1130,4544,400),
 (114,6,'rori_badge','imp_camp','poi_badge',-5633,-5661,350),
 (115,6,'rori_badge','reb_outpost','poi_badge',3664,-6501,400),
 (116,6,'rori_badge','spice_mine','poi_badge',7371,169,350),
 (117,6,'reboutpost','rori','poi',3669,-6586,1000),
 (118,6,'kobala','rori','poi',7304,63,300),
 (119,6,'impencampment','rori','poi',-5651,-5660,1000),
 (120,6,'hyperdrive','rori','poi',-1070,4542,300),
 (121,6,'garyn','rori','poi',-6004,-1851,300),
 (122,6,'borglebat','rori','poi',902,-4933,300),
 (123,6,'cobral','rori','poi',5464,5045,300),
 (124,6,'tortoncave','rori','poi',-1814,-4533,300),
 (125,6,'poacher','rori','poi',773,-2109,300),
 (126,6,'barkmite','rori','poi',3584,5419,300),
 (127,6,'swamptown','rori','poi',-1986,3339,300),
 (128,7,'dearic','talus_region_names','city',422,-3004,1035),
 (129,7,'nashal','talus_region_names','city',4163,5220,795),
 (130,7,'an_imperial_outpost','talus_region_names','outpost',-2178,2300,450),
 (131,7,'talus_badge','durbin','poi_badge',4133,962,350),
 (132,7,'talus_badge','imp_outpost','poi_badge',-2184,2405,350),
 (133,7,'talus_badge','imp_reb_batle','poi_badge',-2452,3846,325),
 (134,7,'talus_badge','aquq_cave','poi_badge',-4425,-1414,325),
 (135,7,'impoutpost','talus','poi',-2193,2494,1000),
 (136,7,'creaturevillage','talus','poi',4174,1162,300),
 (137,7,'impvsreb','talus','poi',-2595,3724,1000),
 (138,7,'aqualishcave','talus','poi',-4268,-1432,300),
 (139,7,'weapondepot','talus','poi',-4899,-3137,1000),
 (140,7,'detainment','talus','poi',4963,-5977,1000),
 (141,7,'corvsflail','talus','poi',2938,6004,300),
 (142,7,'flynock','talus','poi',1508,-858,300),
 (143,7,'erransif','talus','poi',2145,-5576,300),
 (144,7,'aakuan','talus','poi',5939,4562,300),
 (145,7,'khamurrabio','talus','poi',-4816,-4752,300),
 (146,7,'decaymite','talus','poi',-5505,-4680,300),
 (147,7,'binyare','talus','poi',5526,-4073,300),
 (148,8,'bestine','tatooine_region_names','city',-1204,-3692,975),
 (149,8,'mos_espa','tatooine_region_names','city',-2878,2226,1035),
 (150,8,'mos_eisley','tatooine_region_names','city',3569,-4818,1000),
 (151,8,'mos_entha','tatooine_region_names','city',1470,3248,990),
 (152,8,'mos_taike','tatooine_region_names','city',3855,2338,770),
 (153,8,'anchorhead','tatooine_region_names','city',40,-5348,930),
 (154,8,'wayfar','tatooine_region_names','city',-5157,-6549,810),
 (155,8,'tatooine_badge','lars_home','poi_badge',-2579,-5500,325),
 (156,8,'tatooine_badge','bens_hut','poi_badge',-4512,-2270,325),
 (157,8,'tatooine_badge','sarlacc','poi_badge',-6176,-3372,325),
 (158,8,'tatooine_badge','escape_pod','poi_badge',-3930,-4425,325),
 (159,8,'tatooine_badge','krayt_skull','poi_badge',-4650,-4363,325),
 (160,8,'tatooine_badge','krayt_graveyard','poi_badge',7428,4563,350),
 (161,8,'tatooine_badge','fort_tusken','poi_badge',-3969,6267,350),
 (162,8,'jabbaspalace','tatooine','poi',-5856,-6183,1000),
 (163,8,'forttusken','tatooine','poi',-3980,6311,1000),
 (164,8,'jawatraders','tatooine','poi',-6141,1854,300),
 (165,8,'darklighter','tatooine','poi',-718,-6683,300),
 (166,8,'kraytgraveyard','tatooine','poi',6839,4320,300),
 (167,8,'larshomestead','tatooine','poi',-2579,-5500,300),
 (168,8,'kenobishouse','tatooine','poi',-4512,-2270,300),
 (169,8,'sarlacc','tatooine','poi',-6169,-3387,300),
 (170,8,'pod','tatooine','poi',-3931,-4397,300),
 (171,8,'skeleton','tatooine','poi',-4632,-4346,300),
 (172,8,'racingmosespa','tatooine','poi',2380,5000,300),
 (173,9,'an_outpost','yavin4_region_names','outpost',-312,4865,400),
 (174,9,'an_oupost','yavin4_region_names','outpost',-6925,-5707,430),
 (175,9,'yavin_badge','exar_kun','poi_badge',5076,5537,325),
 (176,9,'yavin_badge','blueleaf_temple','poi_badge',-875,-2047,350),
 (177,9,'yavin_badge','woolamander_palace','poi_badge',519,-646,325),
 (178,9,'woolamander','yavin4','poi',467,-693,300),
 (179,9,'blueleaf','yavin4','poi',-976,-2039,300),
 (180,9,'exarkun','yavin4','poi',5163,5539,300),
 (181,9,'massassi','yavin4','poi',-3226,-3139,300);
UNLOCK TABLES;
/*!40000 ALTER TABLE `no_build_zones` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`performance`
--

DROP TABLE IF EXISTS `swgemu`.`performance`;
CREATE TABLE  `swgemu`.`performance` (
  `performanceName` varchar(11) DEFAULT NULL,
  `instrumentAudioId` int(10) unsigned DEFAULT NULL,
  `requiredSong` varchar(21) DEFAULT NULL,
  `requiredInstrument` varchar(11) DEFAULT NULL,
  `requiredDance` varchar(22) DEFAULT NULL,
  `danceVisualId` int(10) unsigned DEFAULT NULL,
  `actionPointsPerLoop` int(10) unsigned DEFAULT NULL,
  `loopDuration` float DEFAULT NULL,
  `type` int(11) DEFAULT NULL,
  `baseXp` int(10) unsigned DEFAULT NULL,
  `flourishXpMod` int(10) unsigned DEFAULT NULL,
  `healMindWound` int(10) unsigned DEFAULT NULL,
  `healShockWound` int(10) unsigned DEFAULT NULL,
  `requiredSkillMod` varchar(21) DEFAULT NULL,
  `requiredSkillModValue` int(10) unsigned DEFAULT NULL,
  `mainloop` varchar(40) DEFAULT NULL,
  `flourish1` varchar(46) DEFAULT NULL,
  `flourish2` varchar(46) DEFAULT NULL,
  `flourish3` varchar(46) DEFAULT NULL,
  `flourish4` varchar(46) DEFAULT NULL,
  `flourish5` varchar(46) DEFAULT NULL,
  `flourish6` varchar(46) DEFAULT NULL,
  `flourish7` varchar(46) DEFAULT NULL,
  `flourish8` varchar(46) DEFAULT NULL,
  `intro` varchar(41) DEFAULT NULL,
  `outro` varchar(41) DEFAULT NULL,
  `ix` int(10) unsigned NOT NULL AUTO_INCREMENT,
  PRIMARY KEY (`ix`),
  KEY `iAudio_ix` (`instrumentAudioId`),
  KEY `iDance_ix` (`danceVisualId`)
) ENGINE=MyISAM AUTO_INCREMENT=155 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`performance`
--

/*!40000 ALTER TABLE `performance` DISABLE KEYS */;
LOCK TABLES `performance` WRITE;
INSERT INTO `swgemu`.`performance` VALUES  ('starwars1',2,'startMusic+starwars1','slitherhorn','',0,28,5,866729052,0,2,4,2,'healing_music_ability',5,'player_music/sound/song04_shorn_main.snd','player_music/sound/song04_shorn_flourish01.snd','player_music/sound/song04_shorn_flourish02.snd','player_music/sound/song04_shorn_flourish03.snd','player_music/sound/song04_shorn_flourish04.snd','player_music/sound/song04_shorn_flourish05.snd','player_music/sound/song04_shorn_flourish06.snd','player_music/sound/song04_shorn_flourish07.snd','player_music/sound/song04_shorn_flourish08.snd','player_music/sound/song04_shorn_intro.snd','player_music/sound/song04_shorn_outro.snd',1),
 ('starwars1',6,'startMusic+starwars1','fizz','',0,32,5,866729052,0,3,6,3,'healing_music_ability',5,'player_music/sound/song04_khorn_main.snd','player_music/sound/song04_khorn_flourish01.snd','player_music/sound/song04_khorn_flourish02.snd','player_music/sound/song04_khorn_flourish03.snd','player_music/sound/song04_khorn_flourish04.snd','player_music/sound/song04_khorn_flourish05.snd','player_music/sound/song04_khorn_flourish06.snd','player_music/sound/song04_khorn_flourish07.snd','player_music/sound/song04_khorn_flourish08.snd','player_music/sound/song04_khorn_intro.snd','player_music/sound/song04_khorn_outro.snd',2),
 ('starwars1',3,'startMusic+starwars1','fanfar','',0,36,5,866729052,0,6,6,3,'healing_music_ability',10,'player_music/sound/song04_shorn_main.snd','player_music/sound/song04_shorn_flourish01.snd','player_music/sound/song04_shorn_flourish02.snd','player_music/sound/song04_shorn_flourish03.snd','player_music/sound/song04_shorn_flourish04.snd','player_music/sound/song04_shorn_flourish05.snd','player_music/sound/song04_shorn_flourish06.snd','player_music/sound/song04_shorn_flourish07.snd','player_music/sound/song04_shorn_flourish08.snd','player_music/sound/song04_shorn_intro.snd','player_music/sound/song04_shorn_outro.snd',3),
 ('starwars1',5,'startMusic+starwars1','kloohorn','',0,36,5,866729052,0,7,8,4,'healing_music_ability',10,'player_music/sound/song04_khorn_main.snd','player_music/sound/song04_khorn_flourish01.snd','player_music/sound/song04_khorn_flourish02.snd','player_music/sound/song04_khorn_flourish03.snd','player_music/sound/song04_khorn_flourish04.snd','player_music/sound/song04_khorn_flourish05.snd','player_music/sound/song04_khorn_flourish06.snd','player_music/sound/song04_khorn_flourish07.snd','player_music/sound/song04_khorn_flourish08.snd','player_music/sound/song04_khorn_intro.snd','player_music/sound/song04_khorn_outro.snd',4),
 ('starwars1',10,'startMusic+starwars1','mandoviol','',0,40,5,866729052,0,9,8,4,'healing_music_ability',15,'player_music/sound/song04_mand_main.snd','player_music/sound/song04_mand_flourish01.snd','player_music/sound/song04_mand_flourish02.snd','player_music/sound/song04_mand_flourish03.snd','player_music/sound/song04_mand_flourish04.snd','player_music/sound/song04_mand_flourish05.snd','player_music/sound/song04_mand_flourish06.snd','player_music/sound/song04_mand_flourish07.snd','player_music/sound/song04_mand_flourish08.snd','player_music/sound/song04_mand_intro.snd','player_music/sound/song04_mand_outro.snd',5),
 ('starwars1',1,'startMusic+starwars1','traz','',0,40,5,866729052,0,9,10,5,'healing_music_ability',15,'player_music/sound/song04_shorn_main.snd','player_music/sound/song04_shorn_flourish01.snd','player_music/sound/song04_shorn_flourish02.snd','player_music/sound/song04_shorn_flourish03.snd','player_music/sound/song04_shorn_flourish04.snd','player_music/sound/song04_shorn_flourish05.snd','player_music/sound/song04_shorn_flourish06.snd','player_music/sound/song04_shorn_flourish07.snd','player_music/sound/song04_shorn_flourish08.snd','player_music/sound/song04_shorn_intro.snd','player_music/sound/song04_shorn_outro.snd',6),
 ('starwars1',7,'startMusic+starwars1','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',15,'player_music/sound/song04_drum_main.snd','player_music/sound/song04_drum_flourish01.snd','player_music/sound/song04_drum_flourish02.snd','player_music/sound/song04_drum_flourish03.snd','player_music/sound/song04_drum_flourish04.snd','player_music/sound/song04_drum_flourish05.snd','player_music/sound/song04_drum_flourish06.snd','player_music/sound/song04_drum_flourish07.snd','player_music/sound/song04_drum_flourish08.snd','player_music/sound/song04_drum_intro.snd','player_music/sound/song04_drum_outro.snd',7),
 ('starwars1',4,'startMusic+starwars1','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',10,'player_music/sound/song04_khorn_main.snd','player_music/sound/song04_khorn_flourish01.snd','player_music/sound/song04_khorn_flourish02.snd','player_music/sound/song04_khorn_flourish03.snd','player_music/sound/song04_khorn_flourish04.snd','player_music/sound/song04_khorn_flourish05.snd','player_music/sound/song04_khorn_flourish06.snd','player_music/sound/song04_khorn_flourish07.snd','player_music/sound/song04_khorn_flourish08.snd','player_music/sound/song04_khorn_intro.snd','player_music/sound/song04_khorn_outro.snd',8),
 ('starwars1',8,'startMusic+starwars1','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',10,'player_music/sound/song04_drum_main.snd','player_music/sound/song04_drum_flourish01.snd','player_music/sound/song04_drum_flourish02.snd','player_music/sound/song04_drum_flourish03.snd','player_music/sound/song04_drum_flourish04.snd','player_music/sound/song04_drum_flourish05.snd','player_music/sound/song04_drum_flourish06.snd','player_music/sound/song04_drum_flourish07.snd','player_music/sound/song04_drum_flourish08.snd','player_music/sound/song04_drum_intro.snd','player_music/sound/song04_drum_outro.snd',9),
 ('starwars1',9,'startMusic+starwars1','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',20,'player_music/sound/song04_nlrg_main.snd','player_music/sound/song04_nlrg_flourish01.snd','player_music/sound/song04_nlrg_flourish02.snd','player_music/sound/song04_nlrg_flourish03.snd','player_music/sound/song04_nlrg_flourish04.snd','player_music/sound/song04_nlrg_flourish05.snd','player_music/sound/song04_nlrg_flourish06.snd','player_music/sound/song04_nlrg_flourish07.snd','player_music/sound/song04_nlrg_flourish08.snd','player_music/sound/song04_nlrg_intro.snd','player_music/sound/song04_nlrg_outro.snd',10),
 ('rock',2,'startMusic+rock','slitherhorn','',0,32,5,866729052,0,3,6,3,'healing_music_ability',10,'player_music/sound/song01_shorn_main.snd','player_music/sound/song01_shorn_flourish01.snd','player_music/sound/song01_shorn_flourish02.snd','player_music/sound/song01_shorn_flourish03.snd','player_music/sound/song01_shorn_flourish04.snd','player_music/sound/song01_shorn_flourish05.snd','player_music/sound/song01_shorn_flourish06.snd','player_music/sound/song01_shorn_flourish07.snd','player_music/sound/song01_shorn_flourish08.snd','player_music/sound/song01_shorn_intro.snd','player_music/sound/song01_shorn_outro.snd',11),
 ('rock',6,'startMusic+rock','fizz','',0,32,5,866729052,0,3,6,3,'healing_music_ability',10,'player_music/sound/song01_khorn_main.snd','player_music/sound/song01_khorn_flourish01.snd','player_music/sound/song01_khorn_flourish02.snd','player_music/sound/song01_khorn_flourish03.snd','player_music/sound/song01_khorn_flourish04.snd','player_music/sound/song01_khorn_flourish05.snd','player_music/sound/song01_khorn_flourish06.snd','player_music/sound/song01_khorn_flourish07.snd','player_music/sound/song01_khorn_flourish08.snd','player_music/sound/song01_khorn_intro.snd','player_music/sound/song01_khorn_outro.snd',12),
 ('rock',3,'startMusic+rock','fanfar','',0,36,5,866729052,0,6,6,3,'healing_music_ability',15,'player_music/sound/song01_shorn_main.snd','player_music/sound/song01_shorn_flourish01.snd','player_music/sound/song01_shorn_flourish02.snd','player_music/sound/song01_shorn_flourish03.snd','player_music/sound/song01_shorn_flourish04.snd','player_music/sound/song01_shorn_flourish05.snd','player_music/sound/song01_shorn_flourish06.snd','player_music/sound/song01_shorn_flourish07.snd','player_music/sound/song01_shorn_flourish08.snd','player_music/sound/song01_shorn_intro.snd','player_music/sound/song01_shorn_outro.snd',13),
 ('rock',5,'startMusic+rock','kloohorn','',0,36,5,866729052,0,7,8,4,'healing_music_ability',15,'player_music/sound/song01_khorn_main.snd','player_music/sound/song01_khorn_flourish01.snd','player_music/sound/song01_khorn_flourish02.snd','player_music/sound/song01_khorn_flourish03.snd','player_music/sound/song01_khorn_flourish04.snd','player_music/sound/song01_khorn_flourish05.snd','player_music/sound/song01_khorn_flourish06.snd','player_music/sound/song01_khorn_flourish07.snd','player_music/sound/song01_khorn_flourish08.snd','player_music/sound/song01_khorn_intro.snd','player_music/sound/song01_khorn_outro.snd',14),
 ('rock',10,'startMusic+rock','mandoviol','',0,40,5,866729052,0,9,8,4,'healing_music_ability',20,'player_music/sound/song01_mand_main.snd','player_music/sound/song01_mand_flourish01.snd','player_music/sound/song01_mand_flourish02.snd','player_music/sound/song01_mand_flourish03.snd','player_music/sound/song01_mand_flourish04.snd','player_music/sound/song01_mand_flourish05.snd','player_music/sound/song01_mand_flourish06.snd','player_music/sound/song01_mand_flourish07.snd','player_music/sound/song01_mand_flourish08.snd','player_music/sound/song01_mand_intro.snd','player_music/sound/song01_mand_outro.snd',15),
 ('rock',1,'startMusic+rock','traz','',0,40,5,866729052,0,9,10,5,'healing_music_ability',20,'player_music/sound/song01_shorn_main.snd','player_music/sound/song01_shorn_flourish01.snd','player_music/sound/song01_shorn_flourish02.snd','player_music/sound/song01_shorn_flourish03.snd','player_music/sound/song01_shorn_flourish04.snd','player_music/sound/song01_shorn_flourish05.snd','player_music/sound/song01_shorn_flourish06.snd','player_music/sound/song01_shorn_flourish07.snd','player_music/sound/song01_shorn_flourish08.snd','player_music/sound/song01_shorn_intro.snd','player_music/sound/song01_shorn_outro.snd',16),
 ('rock',7,'startMusic+rock','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',20,'player_music/sound/song01_drum_main.snd','player_music/sound/song01_drum_flourish01.snd','player_music/sound/song01_drum_flourish02.snd','player_music/sound/song01_drum_flourish03.snd','player_music/sound/song01_drum_flourish04.snd','player_music/sound/song01_drum_flourish05.snd','player_music/sound/song01_drum_flourish06.snd','player_music/sound/song01_drum_flourish07.snd','player_music/sound/song01_drum_flourish08.snd','player_music/sound/song01_drum_intro.snd','player_music/sound/song01_drum_outro.snd',17),
 ('rock',4,'startMusic+rock','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',15,'player_music/sound/song01_khorn_main.snd','player_music/sound/song01_khorn_flourish01.snd','player_music/sound/song01_khorn_flourish02.snd','player_music/sound/song01_khorn_flourish03.snd','player_music/sound/song01_khorn_flourish04.snd','player_music/sound/song01_khorn_flourish05.snd','player_music/sound/song01_khorn_flourish06.snd','player_music/sound/song01_khorn_flourish07.snd','player_music/sound/song01_khorn_flourish08.snd','player_music/sound/song01_khorn_intro.snd','player_music/sound/song01_khorn_outro.snd',18),
 ('rock',8,'startMusic+rock','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',15,'player_music/sound/song01_drum_main.snd','player_music/sound/song01_drum_flourish01.snd','player_music/sound/song01_drum_flourish02.snd','player_music/sound/song01_drum_flourish03.snd','player_music/sound/song01_drum_flourish04.snd','player_music/sound/song01_drum_flourish05.snd','player_music/sound/song01_drum_flourish06.snd','player_music/sound/song01_drum_flourish07.snd','player_music/sound/song01_drum_flourish08.snd','player_music/sound/song01_drum_intro.snd','player_music/sound/song01_drum_outro.snd',19),
 ('rock',9,'startMusic+rock','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',25,'player_music/sound/song01_nlrg_main.snd','player_music/sound/song01_nlrg_flourish01.snd','player_music/sound/song01_nlrg_flourish02.snd','player_music/sound/song01_nlrg_flourish03.snd','player_music/sound/song01_nlrg_flourish04.snd','player_music/sound/song01_nlrg_flourish05.snd','player_music/sound/song01_nlrg_flourish06.snd','player_music/sound/song01_nlrg_flourish07.snd','player_music/sound/song01_nlrg_flourish08.snd','player_music/sound/song01_nlrg_intro.snd','player_music/sound/song01_nlrg_outro.snd',20),
 ('starwars2',2,'startMusic+starwars2','slitherhorn','',0,32,5,866729052,0,4,6,3,'healing_music_ability',20,'player_music/sound/song05_shorn_main.snd','player_music/sound/song05_shorn_flourish01.snd','player_music/sound/song05_shorn_flourish02.snd','player_music/sound/song05_shorn_flourish03.snd','player_music/sound/song05_shorn_flourish04.snd','player_music/sound/song05_shorn_flourish05.snd','player_music/sound/song05_shorn_flourish06.snd','player_music/sound/song05_shorn_flourish07.snd','player_music/sound/song05_shorn_flourish08.snd','player_music/sound/song05_shorn_intro.snd','player_music/sound/song05_shorn_outro.snd',21),
 ('starwars2',6,'startMusic+starwars2','fizz','',0,32,5,866729052,0,4,6,3,'healing_music_ability',20,'player_music/sound/song05_khorn_main.snd','player_music/sound/song05_khorn_flourish01.snd','player_music/sound/song05_khorn_flourish02.snd','player_music/sound/song05_khorn_flourish03.snd','player_music/sound/song05_khorn_flourish04.snd','player_music/sound/song05_khorn_flourish05.snd','player_music/sound/song05_khorn_flourish06.snd','player_music/sound/song05_khorn_flourish07.snd','player_music/sound/song05_khorn_flourish08.snd','player_music/sound/song05_khorn_intro.snd','player_music/sound/song05_khorn_outro.snd',22),
 ('starwars2',3,'startMusic+starwars2','fanfar','',0,36,5,866729052,0,6,6,3,'healing_music_ability',25,'player_music/sound/song05_shorn_main.snd','player_music/sound/song05_shorn_flourish01.snd','player_music/sound/song05_shorn_flourish02.snd','player_music/sound/song05_shorn_flourish03.snd','player_music/sound/song05_shorn_flourish04.snd','player_music/sound/song05_shorn_flourish05.snd','player_music/sound/song05_shorn_flourish06.snd','player_music/sound/song05_shorn_flourish07.snd','player_music/sound/song05_shorn_flourish08.snd','player_music/sound/song05_shorn_intro.snd','player_music/sound/song05_shorn_outro.snd',23),
 ('starwars2',5,'startMusic+starwars2','kloohorn','',0,36,5,866729052,0,7,8,4,'healing_music_ability',25,'player_music/sound/song05_khorn_main.snd','player_music/sound/song05_khorn_flourish01.snd','player_music/sound/song05_khorn_flourish02.snd','player_music/sound/song05_khorn_flourish03.snd','player_music/sound/song05_khorn_flourish04.snd','player_music/sound/song05_khorn_flourish05.snd','player_music/sound/song05_khorn_flourish06.snd','player_music/sound/song05_khorn_flourish07.snd','player_music/sound/song05_khorn_flourish08.snd','player_music/sound/song05_khorn_intro.snd','player_music/sound/song05_khorn_outro.snd',24),
 ('starwars2',10,'startMusic+starwars2','mandoviol','',0,40,5,866729052,0,9,8,4,'healing_music_ability',30,'player_music/sound/song05_mand_main.snd','player_music/sound/song05_mand_flourish01.snd','player_music/sound/song05_mand_flourish02.snd','player_music/sound/song05_mand_flourish03.snd','player_music/sound/song05_mand_flourish04.snd','player_music/sound/song05_mand_flourish05.snd','player_music/sound/song05_mand_flourish06.snd','player_music/sound/song05_mand_flourish07.snd','player_music/sound/song05_mand_flourish08.snd','player_music/sound/song05_mand_intro.snd','player_music/sound/song05_mand_outro.snd',25),
 ('starwars2',1,'startMusic+starwars2','traz','',0,40,5,866729052,0,9,10,5,'healing_music_ability',30,'player_music/sound/song05_shorn_main.snd','player_music/sound/song05_shorn_flourish01.snd','player_music/sound/song05_shorn_flourish02.snd','player_music/sound/song05_shorn_flourish03.snd','player_music/sound/song05_shorn_flourish04.snd','player_music/sound/song05_shorn_flourish05.snd','player_music/sound/song05_shorn_flourish06.snd','player_music/sound/song05_shorn_flourish07.snd','player_music/sound/song05_shorn_flourish08.snd','player_music/sound/song05_shorn_intro.snd','player_music/sound/song05_shorn_outro.snd',26),
 ('starwars2',7,'startMusic+starwars2','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',30,'player_music/sound/song05_drum_main.snd','player_music/sound/song05_drum_flourish01.snd','player_music/sound/song05_drum_flourish02.snd','player_music/sound/song05_drum_flourish03.snd','player_music/sound/song05_drum_flourish04.snd','player_music/sound/song05_drum_flourish05.snd','player_music/sound/song05_drum_flourish06.snd','player_music/sound/song05_drum_flourish07.snd','player_music/sound/song05_drum_flourish08.snd','player_music/sound/song05_drum_intro.snd','player_music/sound/song05_drum_outro.snd',27),
 ('starwars2',4,'startMusic+starwars2','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',25,'player_music/sound/song05_khorn_main.snd','player_music/sound/song05_khorn_flourish01.snd','player_music/sound/song05_khorn_flourish02.snd','player_music/sound/song05_khorn_flourish03.snd','player_music/sound/song05_khorn_flourish04.snd','player_music/sound/song05_khorn_flourish05.snd','player_music/sound/song05_khorn_flourish06.snd','player_music/sound/song05_khorn_flourish07.snd','player_music/sound/song05_khorn_flourish08.snd','player_music/sound/song05_khorn_intro.snd','player_music/sound/song05_khorn_outro.snd',28),
 ('starwars2',8,'startMusic+starwars2','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',25,'player_music/sound/song05_drum_main.snd','player_music/sound/song05_drum_flourish01.snd','player_music/sound/song05_drum_flourish02.snd','player_music/sound/song05_drum_flourish03.snd','player_music/sound/song05_drum_flourish04.snd','player_music/sound/song05_drum_flourish05.snd','player_music/sound/song05_drum_flourish06.snd','player_music/sound/song05_drum_flourish07.snd','player_music/sound/song05_drum_flourish08.snd','player_music/sound/song05_drum_intro.snd','player_music/sound/song05_drum_outro.snd',29),
 ('starwars2',9,'startMusic+starwars2','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',35,'player_music/sound/song05_nlrg_main.snd','player_music/sound/song05_nlrg_flourish01.snd','player_music/sound/song05_nlrg_flourish02.snd','player_music/sound/song05_nlrg_flourish03.snd','player_music/sound/song05_nlrg_flourish04.snd','player_music/sound/song05_nlrg_flourish05.snd','player_music/sound/song05_nlrg_flourish06.snd','player_music/sound/song05_nlrg_flourish07.snd','player_music/sound/song05_nlrg_flourish08.snd','player_music/sound/song05_nlrg_intro.snd','player_music/sound/song05_nlrg_outro.snd',30),
 ('folk',2,'startMusic+folk','slitherhorn','',0,36,5,866729052,0,6,6,3,'healing_music_ability',30,'player_music/sound/song07_shorn_main.snd','player_music/sound/song07_shorn_flourish01.snd','player_music/sound/song07_shorn_flourish02.snd','player_music/sound/song07_shorn_flourish03.snd','player_music/sound/song07_shorn_flourish04.snd','player_music/sound/song07_shorn_flourish05.snd','player_music/sound/song07_shorn_flourish06.snd','player_music/sound/song07_shorn_flourish07.snd','player_music/sound/song07_shorn_flourish08.snd','player_music/sound/song07_shorn_intro.snd','player_music/sound/song07_shorn_outro.snd',31),
 ('folk',6,'startMusic+folk','fizz','',0,36,5,866729052,0,6,6,3,'healing_music_ability',30,'player_music/sound/song07_khorn_main.snd','player_music/sound/song07_khorn_flourish01.snd','player_music/sound/song07_khorn_flourish02.snd','player_music/sound/song07_khorn_flourish03.snd','player_music/sound/song07_khorn_flourish04.snd','player_music/sound/song07_khorn_flourish05.snd','player_music/sound/song07_khorn_flourish06.snd','player_music/sound/song07_khorn_flourish07.snd','player_music/sound/song07_khorn_flourish08.snd','player_music/sound/song07_khorn_intro.snd','player_music/sound/song07_khorn_outro.snd',32),
 ('folk',3,'startMusic+folk','fanfar','',0,36,5,866729052,0,6,6,3,'healing_music_ability',35,'player_music/sound/song07_shorn_main.snd','player_music/sound/song07_shorn_flourish01.snd','player_music/sound/song07_shorn_flourish02.snd','player_music/sound/song07_shorn_flourish03.snd','player_music/sound/song07_shorn_flourish04.snd','player_music/sound/song07_shorn_flourish05.snd','player_music/sound/song07_shorn_flourish06.snd','player_music/sound/song07_shorn_flourish07.snd','player_music/sound/song07_shorn_flourish08.snd','player_music/sound/song07_shorn_intro.snd','player_music/sound/song07_shorn_outro.snd',33),
 ('folk',5,'startMusic+folk','kloohorn','',0,36,5,866729052,0,7,8,4,'healing_music_ability',35,'player_music/sound/song07_khorn_main.snd','player_music/sound/song07_khorn_flourish01.snd','player_music/sound/song07_khorn_flourish02.snd','player_music/sound/song07_khorn_flourish03.snd','player_music/sound/song07_khorn_flourish04.snd','player_music/sound/song07_khorn_flourish05.snd','player_music/sound/song07_khorn_flourish06.snd','player_music/sound/song07_khorn_flourish07.snd','player_music/sound/song07_khorn_flourish08.snd','player_music/sound/song07_khorn_intro.snd','player_music/sound/song07_khorn_outro.snd',34),
 ('folk',10,'startMusic+folk','mandoviol','',0,40,5,866729052,0,9,8,4,'healing_music_ability',35,'player_music/sound/song07_mand_main.snd','player_music/sound/song07_mand_flourish01.snd','player_music/sound/song07_mand_flourish02.snd','player_music/sound/song07_mand_flourish03.snd','player_music/sound/song07_mand_flourish04.snd','player_music/sound/song07_mand_flourish05.snd','player_music/sound/song07_mand_flourish06.snd','player_music/sound/song07_mand_flourish07.snd','player_music/sound/song07_mand_flourish08.snd','player_music/sound/song07_mand_intro.snd','player_music/sound/song07_mand_outro.snd',35),
 ('folk',1,'startMusic+folk','traz','',0,40,5,866729052,0,9,10,5,'healing_music_ability',40,'player_music/sound/song07_shorn_main.snd','player_music/sound/song07_shorn_flourish01.snd','player_music/sound/song07_shorn_flourish02.snd','player_music/sound/song07_shorn_flourish03.snd','player_music/sound/song07_shorn_flourish04.snd','player_music/sound/song07_shorn_flourish05.snd','player_music/sound/song07_shorn_flourish06.snd','player_music/sound/song07_shorn_flourish07.snd','player_music/sound/song07_shorn_flourish08.snd','player_music/sound/song07_shorn_intro.snd','player_music/sound/song07_shorn_outro.snd',36),
 ('folk',7,'startMusic+folk','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',40,'player_music/sound/song07_drum_main.snd','player_music/sound/song07_drum_flourish01.snd','player_music/sound/song07_drum_flourish02.snd','player_music/sound/song07_drum_flourish03.snd','player_music/sound/song07_drum_flourish04.snd','player_music/sound/song07_drum_flourish05.snd','player_music/sound/song07_drum_flourish06.snd','player_music/sound/song07_drum_flourish07.snd','player_music/sound/song07_drum_flourish08.snd','player_music/sound/song07_drum_intro.snd','player_music/sound/song07_drum_outro.snd',37),
 ('folk',4,'startMusic+folk','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',35,'player_music/sound/song07_khorn_main.snd','player_music/sound/song07_khorn_flourish01.snd','player_music/sound/song07_khorn_flourish02.snd','player_music/sound/song07_khorn_flourish03.snd','player_music/sound/song07_khorn_flourish04.snd','player_music/sound/song07_khorn_flourish05.snd','player_music/sound/song07_khorn_flourish06.snd','player_music/sound/song07_khorn_flourish07.snd','player_music/sound/song07_khorn_flourish08.snd','player_music/sound/song07_khorn_intro.snd','player_music/sound/song07_khorn_outro.snd',38),
 ('folk',8,'startMusic+folk','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',35,'player_music/sound/song07_drum_main.snd','player_music/sound/song07_drum_flourish01.snd','player_music/sound/song07_drum_flourish02.snd','player_music/sound/song07_drum_flourish03.snd','player_music/sound/song07_drum_flourish04.snd','player_music/sound/song07_drum_flourish05.snd','player_music/sound/song07_drum_flourish06.snd','player_music/sound/song07_drum_flourish07.snd','player_music/sound/song07_drum_flourish08.snd','player_music/sound/song07_drum_intro.snd','player_music/sound/song07_drum_outro.snd',39),
 ('folk',9,'startMusic+folk','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',45,'player_music/sound/song07_nlrg_main.snd','player_music/sound/song07_nlrg_flourish01.snd','player_music/sound/song07_nlrg_flourish02.snd','player_music/sound/song07_nlrg_flourish03.snd','player_music/sound/song07_nlrg_flourish04.snd','player_music/sound/song07_nlrg_flourish05.snd','player_music/sound/song07_nlrg_flourish06.snd','player_music/sound/song07_nlrg_flourish07.snd','player_music/sound/song07_nlrg_flourish08.snd','player_music/sound/song07_nlrg_intro.snd','player_music/sound/song07_nlrg_outro.snd',40),
 ('starwars3',2,'startMusic+starwars3','slitherhorn','',0,36,5,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song06_shorn_main.snd','player_music/sound/song06_shorn_flourish01.snd','player_music/sound/song06_shorn_flourish02.snd','player_music/sound/song06_shorn_flourish03.snd','player_music/sound/song06_shorn_flourish04.snd','player_music/sound/song06_shorn_flourish05.snd','player_music/sound/song06_shorn_flourish06.snd','player_music/sound/song06_shorn_flourish07.snd','player_music/sound/song06_shorn_flourish08.snd','player_music/sound/song06_shorn_intro.snd','player_music/sound/song06_shorn_outro.snd',41),
 ('starwars3',6,'startMusic+starwars3','fizz','',0,36,5,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song06_khorn_main.snd','player_music/sound/song06_khorn_flourish01.snd','player_music/sound/song06_khorn_flourish02.snd','player_music/sound/song06_khorn_flourish03.snd','player_music/sound/song06_khorn_flourish04.snd','player_music/sound/song06_khorn_flourish05.snd','player_music/sound/song06_khorn_flourish06.snd','player_music/sound/song06_khorn_flourish07.snd','player_music/sound/song06_khorn_flourish08.snd','player_music/sound/song06_khorn_intro.snd','player_music/sound/song06_khorn_outro.snd',42),
 ('starwars3',3,'startMusic+starwars3','fanfar','',0,36,5,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song06_shorn_main.snd','player_music/sound/song06_shorn_flourish01.snd','player_music/sound/song06_shorn_flourish02.snd','player_music/sound/song06_shorn_flourish03.snd','player_music/sound/song06_shorn_flourish04.snd','player_music/sound/song06_shorn_flourish05.snd','player_music/sound/song06_shorn_flourish06.snd','player_music/sound/song06_shorn_flourish07.snd','player_music/sound/song06_shorn_flourish08.snd','player_music/sound/song06_shorn_intro.snd','player_music/sound/song06_shorn_outro.snd',43),
 ('starwars3',5,'startMusic+starwars3','kloohorn','',0,36,5,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song06_khorn_main.snd','player_music/sound/song06_khorn_flourish01.snd','player_music/sound/song06_khorn_flourish02.snd','player_music/sound/song06_khorn_flourish03.snd','player_music/sound/song06_khorn_flourish04.snd','player_music/sound/song06_khorn_flourish05.snd','player_music/sound/song06_khorn_flourish06.snd','player_music/sound/song06_khorn_flourish07.snd','player_music/sound/song06_khorn_flourish08.snd','player_music/sound/song06_khorn_intro.snd','player_music/sound/song06_khorn_outro.snd',44),
 ('starwars3',10,'startMusic+starwars3','mandoviol','',0,40,5,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song06_mand_main.snd','player_music/sound/song06_mand_flourish01.snd','player_music/sound/song06_mand_flourish02.snd','player_music/sound/song06_mand_flourish03.snd','player_music/sound/song06_mand_flourish04.snd','player_music/sound/song06_mand_flourish05.snd','player_music/sound/song06_mand_flourish06.snd','player_music/sound/song06_mand_flourish07.snd','player_music/sound/song06_mand_flourish08.snd','player_music/sound/song06_mand_intro.snd','player_music/sound/song06_mand_outro.snd',45),
 ('starwars3',1,'startMusic+starwars3','traz','',0,40,5,866729052,0,9,10,5,'healing_music_ability',50,'player_music/sound/song06_shorn_main.snd','player_music/sound/song06_shorn_flourish01.snd','player_music/sound/song06_shorn_flourish02.snd','player_music/sound/song06_shorn_flourish03.snd','player_music/sound/song06_shorn_flourish04.snd','player_music/sound/song06_shorn_flourish05.snd','player_music/sound/song06_shorn_flourish06.snd','player_music/sound/song06_shorn_flourish07.snd','player_music/sound/song06_shorn_flourish08.snd','player_music/sound/song06_shorn_intro.snd','player_music/sound/song06_shorn_outro.snd',46),
 ('starwars3',7,'startMusic+starwars3','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',50,'player_music/sound/song06_drum_main.snd','player_music/sound/song06_drum_flourish01.snd','player_music/sound/song06_drum_flourish02.snd','player_music/sound/song06_drum_flourish03.snd','player_music/sound/song06_drum_flourish04.snd','player_music/sound/song06_drum_flourish05.snd','player_music/sound/song06_drum_flourish06.snd','player_music/sound/song06_drum_flourish07.snd','player_music/sound/song06_drum_flourish08.snd','player_music/sound/song06_drum_intro.snd','player_music/sound/song06_drum_outro.snd',47),
 ('starwars3',4,'startMusic+starwars3','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',45,'player_music/sound/song06_khorn_main.snd','player_music/sound/song06_khorn_flourish01.snd','player_music/sound/song06_khorn_flourish02.snd','player_music/sound/song06_khorn_flourish03.snd','player_music/sound/song06_khorn_flourish04.snd','player_music/sound/song06_khorn_flourish05.snd','player_music/sound/song06_khorn_flourish06.snd','player_music/sound/song06_khorn_flourish07.snd','player_music/sound/song06_khorn_flourish08.snd','player_music/sound/song06_khorn_intro.snd','player_music/sound/song06_khorn_outro.snd',48),
 ('starwars3',8,'startMusic+starwars3','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',45,'player_music/sound/song06_drum_main.snd','player_music/sound/song06_drum_flourish01.snd','player_music/sound/song06_drum_flourish02.snd','player_music/sound/song06_drum_flourish03.snd','player_music/sound/song06_drum_flourish04.snd','player_music/sound/song06_drum_flourish05.snd','player_music/sound/song06_drum_flourish06.snd','player_music/sound/song06_drum_flourish07.snd','player_music/sound/song06_drum_flourish08.snd','player_music/sound/song06_drum_intro.snd','player_music/sound/song06_drum_outro.snd',49),
 ('starwars3',9,'startMusic+starwars3','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',55,'player_music/sound/song06_nlrg_main.snd','player_music/sound/song06_nlrg_flourish01.snd','player_music/sound/song06_nlrg_flourish02.snd','player_music/sound/song06_nlrg_flourish03.snd','player_music/sound/song06_nlrg_flourish04.snd','player_music/sound/song06_nlrg_flourish05.snd','player_music/sound/song06_nlrg_flourish06.snd','player_music/sound/song06_nlrg_flourish07.snd','player_music/sound/song06_nlrg_flourish08.snd','player_music/sound/song06_nlrg_intro.snd','player_music/sound/song06_nlrg_outro.snd',50),
 ('ceremonial',2,'startMusic+ceremonial','slitherhorn','',0,40,5,866729052,0,9,8,4,'healing_music_ability',45,'player_music/sound/song09_shorn_main.snd','player_music/sound/song09_shorn_flourish01.snd','player_music/sound/song09_shorn_flourish02.snd','player_music/sound/song09_shorn_flourish03.snd','player_music/sound/song09_shorn_flourish04.snd','player_music/sound/song09_shorn_flourish05.snd','player_music/sound/song09_shorn_flourish06.snd','player_music/sound/song09_shorn_flourish07.snd','player_music/sound/song09_shorn_flourish08.snd','player_music/sound/song09_shorn_intro.snd','player_music/sound/song09_shorn_outro.snd',51),
 ('ceremonial',6,'startMusic+ceremonial','fizz','',0,40,5,866729052,0,9,8,4,'healing_music_ability',45,'player_music/sound/song09_khorn_main.snd','player_music/sound/song09_khorn_flourish01.snd','player_music/sound/song09_khorn_flourish02.snd','player_music/sound/song09_khorn_flourish03.snd','player_music/sound/song09_khorn_flourish04.snd','player_music/sound/song09_khorn_flourish05.snd','player_music/sound/song09_khorn_flourish06.snd','player_music/sound/song09_khorn_flourish07.snd','player_music/sound/song09_khorn_flourish08.snd','player_music/sound/song09_khorn_intro.snd','player_music/sound/song09_khorn_outro.snd',52),
 ('ceremonial',3,'startMusic+ceremonial','fanfar','',0,40,5,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song09_shorn_main.snd','player_music/sound/song09_shorn_flourish01.snd','player_music/sound/song09_shorn_flourish02.snd','player_music/sound/song09_shorn_flourish03.snd','player_music/sound/song09_shorn_flourish04.snd','player_music/sound/song09_shorn_flourish05.snd','player_music/sound/song09_shorn_flourish06.snd','player_music/sound/song09_shorn_flourish07.snd','player_music/sound/song09_shorn_flourish08.snd','player_music/sound/song09_shorn_intro.snd','player_music/sound/song09_shorn_outro.snd',53),
 ('ceremonial',5,'startMusic+ceremonial','kloohorn','',0,40,5,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song09_khorn_main.snd','player_music/sound/song09_khorn_flourish01.snd','player_music/sound/song09_khorn_flourish02.snd','player_music/sound/song09_khorn_flourish03.snd','player_music/sound/song09_khorn_flourish04.snd','player_music/sound/song09_khorn_flourish05.snd','player_music/sound/song09_khorn_flourish06.snd','player_music/sound/song09_khorn_flourish07.snd','player_music/sound/song09_khorn_flourish08.snd','player_music/sound/song09_khorn_intro.snd','player_music/sound/song09_khorn_outro.snd',54),
 ('ceremonial',10,'startMusic+ceremonial','mandoviol','',0,40,5,866729052,0,9,8,4,'healing_music_ability',55,'player_music/sound/song09_mand_main.snd','player_music/sound/song09_mand_flourish01.snd','player_music/sound/song09_mand_flourish02.snd','player_music/sound/song09_mand_flourish03.snd','player_music/sound/song09_mand_flourish04.snd','player_music/sound/song09_mand_flourish05.snd','player_music/sound/song09_mand_flourish06.snd','player_music/sound/song09_mand_flourish07.snd','player_music/sound/song09_mand_flourish08.snd','player_music/sound/song09_mand_intro.snd','player_music/sound/song09_mand_outro.snd',55),
 ('ceremonial',1,'startMusic+ceremonial','traz','',0,40,5,866729052,0,9,10,5,'healing_music_ability',55,'player_music/sound/song09_shorn_main.snd','player_music/sound/song09_shorn_flourish01.snd','player_music/sound/song09_shorn_flourish02.snd','player_music/sound/song09_shorn_flourish03.snd','player_music/sound/song09_shorn_flourish04.snd','player_music/sound/song09_shorn_flourish05.snd','player_music/sound/song09_shorn_flourish06.snd','player_music/sound/song09_shorn_flourish07.snd','player_music/sound/song09_shorn_flourish08.snd','player_music/sound/song09_shorn_intro.snd','player_music/sound/song09_shorn_outro.snd',56),
 ('ceremonial',7,'startMusic+ceremonial','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',55,'player_music/sound/song09_drum_main.snd','player_music/sound/song09_drum_flourish01.snd','player_music/sound/song09_drum_flourish02.snd','player_music/sound/song09_drum_flourish03.snd','player_music/sound/song09_drum_flourish04.snd','player_music/sound/song09_drum_flourish05.snd','player_music/sound/song09_drum_flourish06.snd','player_music/sound/song09_drum_flourish07.snd','player_music/sound/song09_drum_flourish08.snd','player_music/sound/song09_drum_intro.snd','player_music/sound/song09_drum_outro.snd',57),
 ('ceremonial',4,'startMusic+ceremonial','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',50,'player_music/sound/song09_khorn_main.snd','player_music/sound/song09_khorn_flourish01.snd','player_music/sound/song09_khorn_flourish02.snd','player_music/sound/song09_khorn_flourish03.snd','player_music/sound/song09_khorn_flourish04.snd','player_music/sound/song09_khorn_flourish05.snd','player_music/sound/song09_khorn_flourish06.snd','player_music/sound/song09_khorn_flourish07.snd','player_music/sound/song09_khorn_flourish08.snd','player_music/sound/song09_khorn_intro.snd','player_music/sound/song09_khorn_outro.snd',58),
 ('ceremonial',8,'startMusic+ceremonial','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',50,'player_music/sound/song09_drum_main.snd','player_music/sound/song09_drum_flourish01.snd','player_music/sound/song09_drum_flourish02.snd','player_music/sound/song09_drum_flourish03.snd','player_music/sound/song09_drum_flourish04.snd','player_music/sound/song09_drum_flourish05.snd','player_music/sound/song09_drum_flourish06.snd','player_music/sound/song09_drum_flourish07.snd','player_music/sound/song09_drum_flourish08.snd','player_music/sound/song09_drum_intro.snd','player_music/sound/song09_drum_outro.snd',59),
 ('ceremonial',9,'startMusic+ceremonial','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',60,'player_music/sound/song09_nlrg_main.snd','player_music/sound/song09_nlrg_flourish01.snd','player_music/sound/song09_nlrg_flourish02.snd','player_music/sound/song09_nlrg_flourish03.snd','player_music/sound/song09_nlrg_flourish04.snd','player_music/sound/song09_nlrg_flourish05.snd','player_music/sound/song09_nlrg_flourish06.snd','player_music/sound/song09_nlrg_flourish07.snd','player_music/sound/song09_nlrg_flourish08.snd','player_music/sound/song09_nlrg_intro.snd','player_music/sound/song09_nlrg_outro.snd',60),
 ('ballad',2,'startMusic+ballad','slitherhorn','',0,40,5,866729052,0,11,10,5,'healing_music_ability',60,'player_music/sound/song08_shorn_main.snd','player_music/sound/song08_shorn_flourish01.snd','player_music/sound/song08_shorn_flourish02.snd','player_music/sound/song08_shorn_flourish03.snd','player_music/sound/song08_shorn_flourish04.snd','player_music/sound/song08_shorn_flourish05.snd','player_music/sound/song08_shorn_flourish06.snd','player_music/sound/song08_shorn_flourish07.snd','player_music/sound/song08_shorn_flourish08.snd','player_music/sound/song08_shorn_intro.snd','player_music/sound/song08_shorn_outro.snd',61),
 ('ballad',6,'startMusic+ballad','fizz','',0,40,5,866729052,0,11,10,5,'healing_music_ability',60,'player_music/sound/song08_khorn_main.snd','player_music/sound/song08_khorn_flourish01.snd','player_music/sound/song08_khorn_flourish02.snd','player_music/sound/song08_khorn_flourish03.snd','player_music/sound/song08_khorn_flourish04.snd','player_music/sound/song08_khorn_flourish05.snd','player_music/sound/song08_khorn_flourish06.snd','player_music/sound/song08_khorn_flourish07.snd','player_music/sound/song08_khorn_flourish08.snd','player_music/sound/song08_khorn_intro.snd','player_music/sound/song08_khorn_outro.snd',62),
 ('ballad',3,'startMusic+ballad','fanfar','',0,40,5,866729052,0,11,10,5,'healing_music_ability',65,'player_music/sound/song08_shorn_main.snd','player_music/sound/song08_shorn_flourish01.snd','player_music/sound/song08_shorn_flourish02.snd','player_music/sound/song08_shorn_flourish03.snd','player_music/sound/song08_shorn_flourish04.snd','player_music/sound/song08_shorn_flourish05.snd','player_music/sound/song08_shorn_flourish06.snd','player_music/sound/song08_shorn_flourish07.snd','player_music/sound/song08_shorn_flourish08.snd','player_music/sound/song08_shorn_intro.snd','player_music/sound/song08_shorn_outro.snd',63),
 ('ballad',5,'startMusic+ballad','kloohorn','',0,40,5,866729052,0,11,10,5,'healing_music_ability',65,'player_music/sound/song08_khorn_main.snd','player_music/sound/song08_khorn_flourish01.snd','player_music/sound/song08_khorn_flourish02.snd','player_music/sound/song08_khorn_flourish03.snd','player_music/sound/song08_khorn_flourish04.snd','player_music/sound/song08_khorn_flourish05.snd','player_music/sound/song08_khorn_flourish06.snd','player_music/sound/song08_khorn_flourish07.snd','player_music/sound/song08_khorn_flourish08.snd','player_music/sound/song08_khorn_intro.snd','player_music/sound/song08_khorn_outro.snd',64),
 ('ballad',10,'startMusic+ballad','mandoviol','',0,40,5,866729052,0,11,10,5,'healing_music_ability',70,'player_music/sound/song08_mand_main.snd','player_music/sound/song08_mand_flourish01.snd','player_music/sound/song08_mand_flourish02.snd','player_music/sound/song08_mand_flourish03.snd','player_music/sound/song08_mand_flourish04.snd','player_music/sound/song08_mand_flourish05.snd','player_music/sound/song08_mand_flourish06.snd','player_music/sound/song08_mand_flourish07.snd','player_music/sound/song08_mand_flourish08.snd','player_music/sound/song08_mand_intro.snd','player_music/sound/song08_mand_outro.snd',65),
 ('ballad',1,'startMusic+ballad','traz','',0,40,5,866729052,0,11,10,5,'healing_music_ability',70,'player_music/sound/song08_shorn_main.snd','player_music/sound/song08_shorn_flourish01.snd','player_music/sound/song08_shorn_flourish02.snd','player_music/sound/song08_shorn_flourish03.snd','player_music/sound/song08_shorn_flourish04.snd','player_music/sound/song08_shorn_flourish05.snd','player_music/sound/song08_shorn_flourish06.snd','player_music/sound/song08_shorn_flourish07.snd','player_music/sound/song08_shorn_flourish08.snd','player_music/sound/song08_shorn_intro.snd','player_music/sound/song08_shorn_outro.snd',66),
 ('ballad',7,'startMusic+ballad','bandfill','',0,44,5,866729052,0,13,10,5,'healing_music_ability',70,'player_music/sound/song08_drum_main.snd','player_music/sound/song08_drum_flourish01.snd','player_music/sound/song08_drum_flourish02.snd','player_music/sound/song08_drum_flourish03.snd','player_music/sound/song08_drum_flourish04.snd','player_music/sound/song08_drum_flourish05.snd','player_music/sound/song08_drum_flourish06.snd','player_music/sound/song08_drum_flourish07.snd','player_music/sound/song08_drum_flourish08.snd','player_music/sound/song08_drum_intro.snd','player_music/sound/song08_drum_outro.snd',67),
 ('ballad',4,'startMusic+ballad','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',65,'player_music/sound/song08_khorn_main.snd','player_music/sound/song08_khorn_flourish01.snd','player_music/sound/song08_khorn_flourish02.snd','player_music/sound/song08_khorn_flourish03.snd','player_music/sound/song08_khorn_flourish04.snd','player_music/sound/song08_khorn_flourish05.snd','player_music/sound/song08_khorn_flourish06.snd','player_music/sound/song08_khorn_flourish07.snd','player_music/sound/song08_khorn_flourish08.snd','player_music/sound/song08_khorn_intro.snd','player_music/sound/song08_khorn_outro.snd',68),
 ('ballad',8,'startMusic+ballad','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',65,'player_music/sound/song08_drum_main.snd','player_music/sound/song08_drum_flourish01.snd','player_music/sound/song08_drum_flourish02.snd','player_music/sound/song08_drum_flourish03.snd','player_music/sound/song08_drum_flourish04.snd','player_music/sound/song08_drum_flourish05.snd','player_music/sound/song08_drum_flourish06.snd','player_music/sound/song08_drum_flourish07.snd','player_music/sound/song08_drum_flourish08.snd','player_music/sound/song08_drum_intro.snd','player_music/sound/song08_drum_outro.snd',69),
 ('ballad',9,'startMusic+ballad','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',75,'player_music/sound/song08_nlrg_main.snd','player_music/sound/song08_nlrg_flourish01.snd','player_music/sound/song08_nlrg_flourish02.snd','player_music/sound/song08_nlrg_flourish03.snd','player_music/sound/song08_nlrg_flourish04.snd','player_music/sound/song08_nlrg_flourish05.snd','player_music/sound/song08_nlrg_flourish06.snd','player_music/sound/song08_nlrg_flourish07.snd','player_music/sound/song08_nlrg_flourish08.snd','player_music/sound/song08_nlrg_intro.snd','player_music/sound/song08_nlrg_outro.snd',70),
 ('waltz',2,'startMusic+waltz','slitherhorn','',0,44,5,866729052,0,15,12,6,'healing_music_ability',70,'player_music/sound/song10_shorn_main.snd','player_music/sound/song10_shorn_flourish01.snd','player_music/sound/song10_shorn_flourish02.snd','player_music/sound/song10_shorn_flourish03.snd','player_music/sound/song10_shorn_flourish04.snd','player_music/sound/song10_shorn_flourish05.snd','player_music/sound/song10_shorn_flourish06.snd','player_music/sound/song10_shorn_flourish07.snd','player_music/sound/song10_shorn_flourish08.snd','player_music/sound/song10_shorn_intro.snd','player_music/sound/song10_shorn_outro.snd',71),
 ('waltz',6,'startMusic+waltz','fizz','',0,44,5,866729052,0,15,12,6,'healing_music_ability',70,'player_music/sound/song10_khorn_main.snd','player_music/sound/song10_khorn_flourish01.snd','player_music/sound/song10_khorn_flourish02.snd','player_music/sound/song10_khorn_flourish03.snd','player_music/sound/song10_khorn_flourish04.snd','player_music/sound/song10_khorn_flourish05.snd','player_music/sound/song10_khorn_flourish06.snd','player_music/sound/song10_khorn_flourish07.snd','player_music/sound/song10_khorn_flourish08.snd','player_music/sound/song10_khorn_intro.snd','player_music/sound/song10_khorn_outro.snd',72),
 ('waltz',3,'startMusic+waltz','fanfar','',0,44,5,866729052,0,15,12,6,'healing_music_ability',75,'player_music/sound/song10_shorn_main.snd','player_music/sound/song10_shorn_flourish01.snd','player_music/sound/song10_shorn_flourish02.snd','player_music/sound/song10_shorn_flourish03.snd','player_music/sound/song10_shorn_flourish04.snd','player_music/sound/song10_shorn_flourish05.snd','player_music/sound/song10_shorn_flourish06.snd','player_music/sound/song10_shorn_flourish07.snd','player_music/sound/song10_shorn_flourish08.snd','player_music/sound/song10_shorn_intro.snd','player_music/sound/song10_shorn_outro.snd',73),
 ('waltz',5,'startMusic+waltz','kloohorn','',0,44,5,866729052,0,15,12,6,'healing_music_ability',75,'player_music/sound/song10_khorn_main.snd','player_music/sound/song10_khorn_flourish01.snd','player_music/sound/song10_khorn_flourish02.snd','player_music/sound/song10_khorn_flourish03.snd','player_music/sound/song10_khorn_flourish04.snd','player_music/sound/song10_khorn_flourish05.snd','player_music/sound/song10_khorn_flourish06.snd','player_music/sound/song10_khorn_flourish07.snd','player_music/sound/song10_khorn_flourish08.snd','player_music/sound/song10_khorn_intro.snd','player_music/sound/song10_khorn_outro.snd',74),
 ('waltz',10,'startMusic+waltz','mandoviol','',0,44,5,866729052,0,15,12,6,'healing_music_ability',80,'player_music/sound/song10_mand_main.snd','player_music/sound/song10_mand_flourish01.snd','player_music/sound/song10_mand_flourish02.snd','player_music/sound/song10_mand_flourish03.snd','player_music/sound/song10_mand_flourish04.snd','player_music/sound/song10_mand_flourish05.snd','player_music/sound/song10_mand_flourish06.snd','player_music/sound/song10_mand_flourish07.snd','player_music/sound/song10_mand_flourish08.snd','player_music/sound/song10_mand_intro.snd','player_music/sound/song10_mand_outro.snd',75),
 ('waltz',1,'startMusic+waltz','traz','',0,44,5,866729052,0,15,12,6,'healing_music_ability',80,'player_music/sound/song10_shorn_main.snd','player_music/sound/song10_shorn_flourish01.snd','player_music/sound/song10_shorn_flourish02.snd','player_music/sound/song10_shorn_flourish03.snd','player_music/sound/song10_shorn_flourish04.snd','player_music/sound/song10_shorn_flourish05.snd','player_music/sound/song10_shorn_flourish06.snd','player_music/sound/song10_shorn_flourish07.snd','player_music/sound/song10_shorn_flourish08.snd','player_music/sound/song10_shorn_intro.snd','player_music/sound/song10_shorn_outro.snd',76),
 ('waltz',7,'startMusic+waltz','bandfill','',0,44,5,866729052,0,15,12,6,'healing_music_ability',80,'player_music/sound/song10_drum_main.snd','player_music/sound/song10_drum_flourish01.snd','player_music/sound/song10_drum_flourish02.snd','player_music/sound/song10_drum_flourish03.snd','player_music/sound/song10_drum_flourish04.snd','player_music/sound/song10_drum_flourish05.snd','player_music/sound/song10_drum_flourish06.snd','player_music/sound/song10_drum_flourish07.snd','player_music/sound/song10_drum_flourish08.snd','player_music/sound/song10_drum_intro.snd','player_music/sound/song10_drum_outro.snd',77),
 ('waltz',4,'startMusic+waltz','flutedroopy','',0,44,5,866729052,0,15,12,6,'healing_music_ability',75,'player_music/sound/song10_khorn_main.snd','player_music/sound/song10_khorn_flourish01.snd','player_music/sound/song10_khorn_flourish02.snd','player_music/sound/song10_khorn_flourish03.snd','player_music/sound/song10_khorn_flourish04.snd','player_music/sound/song10_khorn_flourish05.snd','player_music/sound/song10_khorn_flourish06.snd','player_music/sound/song10_khorn_flourish07.snd','player_music/sound/song10_khorn_flourish08.snd','player_music/sound/song10_khorn_intro.snd','player_music/sound/song10_khorn_outro.snd',78),
 ('waltz',8,'startMusic+waltz','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',75,'player_music/sound/song10_drum_main.snd','player_music/sound/song10_drum_flourish01.snd','player_music/sound/song10_drum_flourish02.snd','player_music/sound/song10_drum_flourish03.snd','player_music/sound/song10_drum_flourish04.snd','player_music/sound/song10_drum_flourish05.snd','player_music/sound/song10_drum_flourish06.snd','player_music/sound/song10_drum_flourish07.snd','player_music/sound/song10_drum_flourish08.snd','player_music/sound/song10_drum_intro.snd','player_music/sound/song10_drum_outro.snd',79),
 ('waltz',9,'startMusic+waltz','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',85,'player_music/sound/song10_nlrg_main.snd','player_music/sound/song10_nlrg_flourish01.snd','player_music/sound/song10_nlrg_flourish02.snd','player_music/sound/song10_nlrg_flourish03.snd','player_music/sound/song10_nlrg_flourish04.snd','player_music/sound/song10_nlrg_flourish05.snd','player_music/sound/song10_nlrg_flourish06.snd','player_music/sound/song10_nlrg_flourish07.snd','player_music/sound/song10_nlrg_flourish08.snd','player_music/sound/song10_nlrg_intro.snd','player_music/sound/song10_nlrg_outro.snd',80),
 ('jazz',2,'startMusic+jazz','slitherhorn','',0,48,5,866729052,0,17,12,6,'healing_music_ability',85,'player_music/sound/song02_shorn_main.snd','player_music/sound/song02_shorn_flourish01.snd','player_music/sound/song02_shorn_flourish02.snd','player_music/sound/song02_shorn_flourish03.snd','player_music/sound/song02_shorn_flourish04.snd','player_music/sound/song02_shorn_flourish05.snd','player_music/sound/song02_shorn_flourish06.snd','player_music/sound/song02_shorn_flourish07.snd','player_music/sound/song02_shorn_flourish08.snd','player_music/sound/song02_shorn_intro.snd','player_music/sound/song02_shorn_outro.snd',81),
 ('jazz',6,'startMusic+jazz','fizz','',0,48,5,866729052,0,17,12,6,'healing_music_ability',85,'player_music/sound/song02_khorn_main.snd','player_music/sound/song02_khorn_flourish01.snd','player_music/sound/song02_khorn_flourish02.snd','player_music/sound/song02_khorn_flourish03.snd','player_music/sound/song02_khorn_flourish04.snd','player_music/sound/song02_khorn_flourish05.snd','player_music/sound/song02_khorn_flourish06.snd','player_music/sound/song02_khorn_flourish07.snd','player_music/sound/song02_khorn_flourish08.snd','player_music/sound/song02_khorn_intro.snd','player_music/sound/song02_khorn_outro.snd',82),
 ('jazz',3,'startMusic+jazz','fanfar','',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_shorn_main.snd','player_music/sound/song02_shorn_flourish01.snd','player_music/sound/song02_shorn_flourish02.snd','player_music/sound/song02_shorn_flourish03.snd','player_music/sound/song02_shorn_flourish04.snd','player_music/sound/song02_shorn_flourish05.snd','player_music/sound/song02_shorn_flourish06.snd','player_music/sound/song02_shorn_flourish07.snd','player_music/sound/song02_shorn_flourish08.snd','player_music/sound/song02_shorn_intro.snd','player_music/sound/song02_shorn_outro.snd',83),
 ('jazz',5,'startMusic+jazz','kloohorn','',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_khorn_main.snd','player_music/sound/song02_khorn_flourish01.snd','player_music/sound/song02_khorn_flourish02.snd','player_music/sound/song02_khorn_flourish03.snd','player_music/sound/song02_khorn_flourish04.snd','player_music/sound/song02_khorn_flourish05.snd','player_music/sound/song02_khorn_flourish06.snd','player_music/sound/song02_khorn_flourish07.snd','player_music/sound/song02_khorn_flourish08.snd','player_music/sound/song02_khorn_intro.snd','player_music/sound/song02_khorn_outro.snd',84),
 ('jazz',10,'startMusic+jazz','mandoviol','',0,48,5,866729052,0,17,12,6,'healing_music_ability',95,'player_music/sound/song02_mand_main.snd','player_music/sound/song02_mand_flourish01.snd','player_music/sound/song02_mand_flourish02.snd','player_music/sound/song02_mand_flourish03.snd','player_music/sound/song02_mand_flourish04.snd','player_music/sound/song02_mand_flourish05.snd','player_music/sound/song02_mand_flourish06.snd','player_music/sound/song02_mand_flourish07.snd','player_music/sound/song02_mand_flourish08.snd','player_music/sound/song02_mand_intro.snd','player_music/sound/song02_mand_outro.snd',85),
 ('jazz',1,'startMusic+jazz','traz','',0,48,5,866729052,0,17,12,6,'healing_music_ability',95,'player_music/sound/song02_shorn_main.snd','player_music/sound/song02_shorn_flourish01.snd','player_music/sound/song02_shorn_flourish02.snd','player_music/sound/song02_shorn_flourish03.snd','player_music/sound/song02_shorn_flourish04.snd','player_music/sound/song02_shorn_flourish05.snd','player_music/sound/song02_shorn_flourish06.snd','player_music/sound/song02_shorn_flourish07.snd','player_music/sound/song02_shorn_flourish08.snd','player_music/sound/song02_shorn_intro.snd','player_music/sound/song02_shorn_outro.snd',86),
 ('jazz',7,'startMusic+jazz','bandfill','',0,48,5,866729052,0,17,12,6,'healing_music_ability',95,'player_music/sound/song02_drum_main.snd','player_music/sound/song02_drum_flourish01.snd','player_music/sound/song02_drum_flourish02.snd','player_music/sound/song02_drum_flourish03.snd','player_music/sound/song02_drum_flourish04.snd','player_music/sound/song02_drum_flourish05.snd','player_music/sound/song02_drum_flourish06.snd','player_music/sound/song02_drum_flourish07.snd','player_music/sound/song02_drum_flourish08.snd','player_music/sound/song02_drum_intro.snd','player_music/sound/song02_drum_outro.snd',87),
 ('jazz',4,'startMusic+jazz','flutedroopy','',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_khorn_main.snd','player_music/sound/song02_khorn_flourish01.snd','player_music/sound/song02_khorn_flourish02.snd','player_music/sound/song02_khorn_flourish03.snd','player_music/sound/song02_khorn_flourish04.snd','player_music/sound/song02_khorn_flourish05.snd','player_music/sound/song02_khorn_flourish06.snd','player_music/sound/song02_khorn_flourish07.snd','player_music/sound/song02_khorn_flourish08.snd','player_music/sound/song02_khorn_intro.snd','player_music/sound/song02_khorn_outro.snd',88),
 ('jazz',8,'startMusic+jazz','omnibox','',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_drum_main.snd','player_music/sound/song02_drum_flourish01.snd','player_music/sound/song02_drum_flourish02.snd','player_music/sound/song02_drum_flourish03.snd','player_music/sound/song02_drum_flourish04.snd','player_music/sound/song02_drum_flourish05.snd','player_music/sound/song02_drum_flourish06.snd','player_music/sound/song02_drum_flourish07.snd','player_music/sound/song02_drum_flourish08.snd','player_music/sound/song02_drum_intro.snd','player_music/sound/song02_drum_outro.snd',89),
 ('jazz',9,'startMusic+jazz','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song02_nlrg_main.snd','player_music/sound/song02_nlrg_flourish01.snd','player_music/sound/song02_nlrg_flourish02.snd','player_music/sound/song02_nlrg_flourish03.snd','player_music/sound/song02_nlrg_flourish04.snd','player_music/sound/song02_nlrg_flourish05.snd','player_music/sound/song02_nlrg_flourish06.snd','player_music/sound/song02_nlrg_flourish07.snd','player_music/sound/song02_nlrg_flourish08.snd','player_music/sound/song02_nlrg_intro.snd','player_music/sound/song02_nlrg_outro.snd',90),
 ('virtuoso',2,'startMusic+virtuoso','slitherhorn','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_shorn_main.snd','player_music/sound/song03_shorn_flourish01.snd','player_music/sound/song03_shorn_flourish02.snd','player_music/sound/song03_shorn_flourish03.snd','player_music/sound/song03_shorn_flourish04.snd','player_music/sound/song03_shorn_flourish05.snd','player_music/sound/song03_shorn_flourish06.snd','player_music/sound/song03_shorn_flourish07.snd','player_music/sound/song03_shorn_flourish08.snd','player_music/sound/song03_shorn_intro.snd','player_music/sound/song03_shorn_outro.snd',91),
 ('virtuoso',6,'startMusic+virtuoso','fizz','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_khorn_main.snd','player_music/sound/song03_khorn_flourish01.snd','player_music/sound/song03_khorn_flourish02.snd','player_music/sound/song03_khorn_flourish03.snd','player_music/sound/song03_khorn_flourish04.snd','player_music/sound/song03_khorn_flourish05.snd','player_music/sound/song03_khorn_flourish06.snd','player_music/sound/song03_khorn_flourish07.snd','player_music/sound/song03_khorn_flourish08.snd','player_music/sound/song03_khorn_intro.snd','player_music/sound/song03_khorn_outro.snd',92),
 ('virtuoso',3,'startMusic+virtuoso','fanfar','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_shorn_main.snd','player_music/sound/song03_shorn_flourish01.snd','player_music/sound/song03_shorn_flourish02.snd','player_music/sound/song03_shorn_flourish03.snd','player_music/sound/song03_shorn_flourish04.snd','player_music/sound/song03_shorn_flourish05.snd','player_music/sound/song03_shorn_flourish06.snd','player_music/sound/song03_shorn_flourish07.snd','player_music/sound/song03_shorn_flourish08.snd','player_music/sound/song03_shorn_intro.snd','player_music/sound/song03_shorn_outro.snd',93),
 ('virtuoso',5,'startMusic+virtuoso','kloohorn','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_khorn_main.snd','player_music/sound/song03_khorn_flourish01.snd','player_music/sound/song03_khorn_flourish02.snd','player_music/sound/song03_khorn_flourish03.snd','player_music/sound/song03_khorn_flourish04.snd','player_music/sound/song03_khorn_flourish05.snd','player_music/sound/song03_khorn_flourish06.snd','player_music/sound/song03_khorn_flourish07.snd','player_music/sound/song03_khorn_flourish08.snd','player_music/sound/song03_khorn_intro.snd','player_music/sound/song03_khorn_outro.snd',94),
 ('virtuoso',10,'startMusic+virtuoso','mandoviol','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_mand_main.snd','player_music/sound/song03_mand_flourish01.snd','player_music/sound/song03_mand_flourish02.snd','player_music/sound/song03_mand_flourish03.snd','player_music/sound/song03_mand_flourish04.snd','player_music/sound/song03_mand_flourish05.snd','player_music/sound/song03_mand_flourish06.snd','player_music/sound/song03_mand_flourish07.snd','player_music/sound/song03_mand_flourish08.snd','player_music/sound/song03_mand_intro.snd','player_music/sound/song03_mand_outro.snd',95),
 ('virtuoso',1,'startMusic+virtuoso','traz','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_shorn_main.snd','player_music/sound/song03_shorn_flourish01.snd','player_music/sound/song03_shorn_flourish02.snd','player_music/sound/song03_shorn_flourish03.snd','player_music/sound/song03_shorn_flourish04.snd','player_music/sound/song03_shorn_flourish05.snd','player_music/sound/song03_shorn_flourish06.snd','player_music/sound/song03_shorn_flourish07.snd','player_music/sound/song03_shorn_flourish08.snd','player_music/sound/song03_shorn_intro.snd','player_music/sound/song03_shorn_outro.snd',96),
 ('virtuoso',7,'startMusic+virtuoso','bandfill','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_drum_main.snd','player_music/sound/song03_drum_flourish01.snd','player_music/sound/song03_drum_flourish02.snd','player_music/sound/song03_drum_flourish03.snd','player_music/sound/song03_drum_flourish04.snd','player_music/sound/song03_drum_flourish05.snd','player_music/sound/song03_drum_flourish06.snd','player_music/sound/song03_drum_flourish07.snd','player_music/sound/song03_drum_flourish08.snd','player_music/sound/song03_drum_intro.snd','player_music/sound/song03_drum_outro.snd',97),
 ('virtuoso',4,'startMusic+virtuoso','flutedroopy','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_khorn_main.snd','player_music/sound/song03_khorn_flourish01.snd','player_music/sound/song03_khorn_flourish02.snd','player_music/sound/song03_khorn_flourish03.snd','player_music/sound/song03_khorn_flourish04.snd','player_music/sound/song03_khorn_flourish05.snd','player_music/sound/song03_khorn_flourish06.snd','player_music/sound/song03_khorn_flourish07.snd','player_music/sound/song03_khorn_flourish08.snd','player_music/sound/song03_khorn_intro.snd','player_music/sound/song03_khorn_outro.snd',98),
 ('virtuoso',8,'startMusic+virtuoso','omnibox','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_drum_main.snd','player_music/sound/song03_drum_flourish01.snd','player_music/sound/song03_drum_flourish02.snd','player_music/sound/song03_drum_flourish03.snd','player_music/sound/song03_drum_flourish04.snd','player_music/sound/song03_drum_flourish05.snd','player_music/sound/song03_drum_flourish06.snd','player_music/sound/song03_drum_flourish07.snd','player_music/sound/song03_drum_flourish08.snd','player_music/sound/song03_drum_intro.snd','player_music/sound/song03_drum_outro.snd',99),
 ('virtuoso',9,'startMusic+virtuoso','nalargon','',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_nlrg_main.snd','player_music/sound/song03_nlrg_flourish01.snd','player_music/sound/song03_nlrg_flourish02.snd','player_music/sound/song03_nlrg_flourish03.snd','player_music/sound/song03_nlrg_flourish04.snd','player_music/sound/song03_nlrg_flourish05.snd','player_music/sound/song03_nlrg_flourish06.snd','player_music/sound/song03_nlrg_flourish07.snd','player_music/sound/song03_nlrg_flourish08.snd','player_music/sound/song03_nlrg_intro.snd','player_music/sound/song03_nlrg_outro.snd',100),
 ('western',2,'startMusic+western','slitherhorn','',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song16_shorn_main.snd','player_music/sound/song16_shorn_flourish01.snd','player_music/sound/song16_shorn_flourish02.snd','player_music/sound/song16_shorn_flourish03.snd','player_music/sound/song16_shorn_flourish04.snd','player_music/sound/song16_shorn_flourish05.snd','player_music/sound/song16_shorn_flourish06.snd','player_music/sound/song16_shorn_flourish07.snd','player_music/sound/song16_shorn_flourish08.snd','player_music/sound/song16_shorn_intro.snd','player_music/sound/song16_shorn_outro.snd',101),
 ('western',6,'startMusic+western','fizz','',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song16_khorn_main.snd','player_music/sound/song16_khorn_flourish01.snd','player_music/sound/song16_khorn_flourish02.snd','player_music/sound/song16_khorn_flourish03.snd','player_music/sound/song16_khorn_flourish04.snd','player_music/sound/song16_khorn_flourish05.snd','player_music/sound/song16_khorn_flourish06.snd','player_music/sound/song16_khorn_flourish07.snd','player_music/sound/song16_khorn_flourish08.snd','player_music/sound/song16_khorn_intro.snd','player_music/sound/song16_khorn_outro.snd',102),
 ('western',3,'startMusic+western','fanfar','',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song16_shorn_main.snd','player_music/sound/song16_shorn_flourish01.snd','player_music/sound/song16_shorn_flourish02.snd','player_music/sound/song16_shorn_flourish03.snd','player_music/sound/song16_shorn_flourish04.snd','player_music/sound/song16_shorn_flourish05.snd','player_music/sound/song16_shorn_flourish06.snd','player_music/sound/song16_shorn_flourish07.snd','player_music/sound/song16_shorn_flourish08.snd','player_music/sound/song16_shorn_intro.snd','player_music/sound/song16_shorn_outro.snd',103),
 ('western',5,'startMusic+western','kloohorn','',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song16_khorn_main.snd','player_music/sound/song16_khorn_flourish01.snd','player_music/sound/song16_khorn_flourish02.snd','player_music/sound/song16_khorn_flourish03.snd','player_music/sound/song16_khorn_flourish04.snd','player_music/sound/song16_khorn_flourish05.snd','player_music/sound/song16_khorn_flourish06.snd','player_music/sound/song16_khorn_flourish07.snd','player_music/sound/song16_khorn_flourish08.snd','player_music/sound/song16_khorn_intro.snd','player_music/sound/song16_khorn_outro.snd',104);
INSERT INTO `swgemu`.`performance` VALUES  ('western',10,'startMusic+western','mandoviol','',0,40,6.43,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song16_mand_main.snd','player_music/sound/song16_mand_flourish01.snd','player_music/sound/song16_mand_flourish02.snd','player_music/sound/song16_mand_flourish03.snd','player_music/sound/song16_mand_flourish04.snd','player_music/sound/song16_mand_flourish05.snd','player_music/sound/song16_mand_flourish06.snd','player_music/sound/song16_mand_flourish07.snd','player_music/sound/song16_mand_flourish08.snd','player_music/sound/song16_mand_intro.snd','player_music/sound/song16_mand_outro.snd',105),
 ('western',1,'startMusic+western','traz','',0,40,6.43,866729052,0,9,10,5,'healing_music_ability',50,'player_music/sound/song16_shorn_main.snd','player_music/sound/song16_shorn_flourish01.snd','player_music/sound/song16_shorn_flourish02.snd','player_music/sound/song16_shorn_flourish03.snd','player_music/sound/song16_shorn_flourish04.snd','player_music/sound/song16_shorn_flourish05.snd','player_music/sound/song16_shorn_flourish06.snd','player_music/sound/song16_shorn_flourish07.snd','player_music/sound/song16_shorn_flourish08.snd','player_music/sound/song16_shorn_intro.snd','player_music/sound/song16_shorn_outro.snd',106),
 ('western',7,'startMusic+western','bandfill','',0,44,6.43,866729052,0,13,10,5,'healing_music_ability',50,'player_music/sound/song16_drum_main.snd','player_music/sound/song16_drum_flourish01.snd','player_music/sound/song16_drum_flourish02.snd','player_music/sound/song16_drum_flourish03.snd','player_music/sound/song16_drum_flourish04.snd','player_music/sound/song16_drum_flourish05.snd','player_music/sound/song16_drum_flourish06.snd','player_music/sound/song16_drum_flourish07.snd','player_music/sound/song16_drum_flourish08.snd','player_music/sound/song16_drum_intro.snd','player_music/sound/song16_drum_outro.snd',107),
 ('western',4,'startMusic+western','flutedroopy','',0,44,6.43,866729052,0,15,12,6,'healing_music_ability',45,'player_music/sound/song16_khorn_main.snd','player_music/sound/song16_khorn_flourish01.snd','player_music/sound/song16_khorn_flourish02.snd','player_music/sound/song16_khorn_flourish03.snd','player_music/sound/song16_khorn_flourish04.snd','player_music/sound/song16_khorn_flourish05.snd','player_music/sound/song16_khorn_flourish06.snd','player_music/sound/song16_khorn_flourish07.snd','player_music/sound/song16_khorn_flourish08.snd','player_music/sound/song16_khorn_intro.snd','player_music/sound/song16_khorn_outro.snd',108),
 ('western',8,'startMusic+western','omnibox','',0,48,6.43,866729052,0,17,12,6,'healing_music_ability',45,'player_music/sound/song16_drum_main.snd','player_music/sound/song16_drum_flourish01.snd','player_music/sound/song16_drum_flourish02.snd','player_music/sound/song16_drum_flourish03.snd','player_music/sound/song16_drum_flourish04.snd','player_music/sound/song16_drum_flourish05.snd','player_music/sound/song16_drum_flourish06.snd','player_music/sound/song16_drum_flourish07.snd','player_music/sound/song16_drum_flourish08.snd','player_music/sound/song16_drum_intro.snd','player_music/sound/song16_drum_outro.snd',109),
 ('western',9,'startMusic+western','nalargon','',0,48,6.43,866729052,0,20,14,7,'healing_music_ability',55,'player_music/sound/song16_nlrg_main.snd','player_music/sound/song16_nlrg_flourish01.snd','player_music/sound/song16_nlrg_flourish02.snd','player_music/sound/song16_nlrg_flourish03.snd','player_music/sound/song16_nlrg_flourish04.snd','player_music/sound/song16_nlrg_flourish05.snd','player_music/sound/song16_nlrg_flourish06.snd','player_music/sound/song16_nlrg_flourish07.snd','player_music/sound/song16_nlrg_flourish08.snd','player_music/sound/song16_nlrg_intro.snd','player_music/sound/song16_nlrg_outro.snd',110),
 ('starwars4',2,'startMusic+starwars4','slitherhorn','',0,36,5.81,866729052,0,8,9,2,'healing_music_ability',40,'player_music/sound/song19_shorn_main.snd','player_music/sound/song19_shorn_flourish01.snd','player_music/sound/song19_shorn_flourish02.snd','player_music/sound/song19_shorn_flourish03.snd','player_music/sound/song19_shorn_flourish04.snd','player_music/sound/song19_shorn_flourish05.snd','player_music/sound/song19_shorn_flourish06.snd','player_music/sound/song19_shorn_flourish07.snd','player_music/sound/song19_shorn_flourish08.snd','player_music/sound/song19_shorn_intro.snd','player_music/sound/song19_shorn_outro.snd',111),
 ('starwars4',6,'startMusic+starwars4','fizz','',0,36,5.81,866729052,0,8,9,3,'healing_music_ability',40,'player_music/sound/song19_khorn_main.snd','player_music/sound/song19_khorn_flourish01.snd','player_music/sound/song19_khorn_flourish02.snd','player_music/sound/song19_khorn_flourish03.snd','player_music/sound/song19_khorn_flourish04.snd','player_music/sound/song19_khorn_flourish05.snd','player_music/sound/song19_khorn_flourish06.snd','player_music/sound/song19_khorn_flourish07.snd','player_music/sound/song19_khorn_flourish08.snd','player_music/sound/song19_khorn_intro.snd','player_music/sound/song19_khorn_outro.snd',112),
 ('starwars4',3,'startMusic+starwars4','fanfar','',0,36,5.81,866729052,0,8,9,3,'healing_music_ability',45,'player_music/sound/song19_shorn_main.snd','player_music/sound/song19_shorn_flourish01.snd','player_music/sound/song19_shorn_flourish02.snd','player_music/sound/song19_shorn_flourish03.snd','player_music/sound/song19_shorn_flourish04.snd','player_music/sound/song19_shorn_flourish05.snd','player_music/sound/song19_shorn_flourish06.snd','player_music/sound/song19_shorn_flourish07.snd','player_music/sound/song19_shorn_flourish08.snd','player_music/sound/song19_shorn_intro.snd','player_music/sound/song19_shorn_outro.snd',113),
 ('starwars4',5,'startMusic+starwars4','kloohorn','',0,36,5.81,866729052,0,8,9,4,'healing_music_ability',45,'player_music/sound/song19_khorn_main.snd','player_music/sound/song19_khorn_flourish01.snd','player_music/sound/song19_khorn_flourish02.snd','player_music/sound/song19_khorn_flourish03.snd','player_music/sound/song19_khorn_flourish04.snd','player_music/sound/song19_khorn_flourish05.snd','player_music/sound/song19_khorn_flourish06.snd','player_music/sound/song19_khorn_flourish07.snd','player_music/sound/song19_khorn_flourish08.snd','player_music/sound/song19_khorn_intro.snd','player_music/sound/song19_khorn_outro.snd',114),
 ('starwars4',10,'startMusic+starwars4','mandoviol','',0,40,5.81,866729052,0,10,9,4,'healing_music_ability',50,'player_music/sound/song19_mand_main.snd','player_music/sound/song19_mand_flourish01.snd','player_music/sound/song19_mand_flourish02.snd','player_music/sound/song19_mand_flourish03.snd','player_music/sound/song19_mand_flourish04.snd','player_music/sound/song19_mand_flourish05.snd','player_music/sound/song19_mand_flourish06.snd','player_music/sound/song19_mand_flourish07.snd','player_music/sound/song19_mand_flourish08.snd','player_music/sound/song19_mand_intro.snd','player_music/sound/song19_mand_outro.snd',115),
 ('starwars4',1,'startMusic+starwars4','traz','',0,40,5.81,866729052,0,10,11,5,'healing_music_ability',50,'player_music/sound/song19_shorn_main.snd','player_music/sound/song19_shorn_flourish01.snd','player_music/sound/song19_shorn_flourish02.snd','player_music/sound/song19_shorn_flourish03.snd','player_music/sound/song19_shorn_flourish04.snd','player_music/sound/song19_shorn_flourish05.snd','player_music/sound/song19_shorn_flourish06.snd','player_music/sound/song19_shorn_flourish07.snd','player_music/sound/song19_shorn_flourish08.snd','player_music/sound/song19_shorn_intro.snd','player_music/sound/song19_shorn_outro.snd',116),
 ('starwars4',7,'startMusic+starwars4','bandfill','',0,44,5.81,866729052,0,14,11,5,'healing_music_ability',50,'player_music/sound/song19_drum_main.snd','player_music/sound/song19_drum_flourish01.snd','player_music/sound/song19_drum_flourish02.snd','player_music/sound/song19_drum_flourish03.snd','player_music/sound/song19_drum_flourish04.snd','player_music/sound/song19_drum_flourish05.snd','player_music/sound/song19_drum_flourish06.snd','player_music/sound/song19_drum_flourish07.snd','player_music/sound/song19_drum_flourish08.snd','player_music/sound/song19_drum_intro.snd','player_music/sound/song19_drum_outro.snd',117),
 ('starwars4',4,'startMusic+starwars4','flutedroopy','',0,44,5.81,866729052,0,16,13,6,'healing_music_ability',45,'player_music/sound/song19_khorn_main.snd','player_music/sound/song19_khorn_flourish01.snd','player_music/sound/song19_khorn_flourish02.snd','player_music/sound/song19_khorn_flourish03.snd','player_music/sound/song19_khorn_flourish04.snd','player_music/sound/song19_khorn_flourish05.snd','player_music/sound/song19_khorn_flourish06.snd','player_music/sound/song19_khorn_flourish07.snd','player_music/sound/song19_khorn_flourish08.snd','player_music/sound/song19_khorn_intro.snd','player_music/sound/song19_khorn_outro.snd',118),
 ('starwars4',8,'startMusic+starwars4','omnibox','',0,48,5.81,866729052,0,17,12,6,'healing_music_ability',45,'player_music/sound/song19_drum_main.snd','player_music/sound/song19_drum_flourish01.snd','player_music/sound/song19_drum_flourish02.snd','player_music/sound/song19_drum_flourish03.snd','player_music/sound/song19_drum_flourish04.snd','player_music/sound/song19_drum_flourish05.snd','player_music/sound/song19_drum_flourish06.snd','player_music/sound/song19_drum_flourish07.snd','player_music/sound/song19_drum_flourish08.snd','player_music/sound/song19_drum_intro.snd','player_music/sound/song19_drum_outro.snd',119),
 ('starwars4',9,'startMusic+starwars4','nalargon','',0,48,5.81,866729052,0,20,14,7,'healing_music_ability',55,'player_music/sound/song19_nlrg_main.snd','player_music/sound/song19_nlrg_flourish01.snd','player_music/sound/song19_nlrg_flourish02.snd','player_music/sound/song19_nlrg_flourish03.snd','player_music/sound/song19_nlrg_flourish04.snd','player_music/sound/song19_nlrg_flourish05.snd','player_music/sound/song19_nlrg_flourish06.snd','player_music/sound/song19_nlrg_flourish07.snd','player_music/sound/song19_nlrg_flourish08.snd','player_music/sound/song19_nlrg_intro.snd','player_music/sound/song19_nlrg_outro.snd',120),
 ('funk',2,'startMusic+funk','slitherhorn','',0,40,6.4,866729052,0,13,10,5,'healing_music_ability',60,'player_music/sound/song12_shorn_main.snd','player_music/sound/song12_shorn_flourish01.snd','player_music/sound/song12_shorn_flourish02.snd','player_music/sound/song12_shorn_flourish03.snd','player_music/sound/song12_shorn_flourish04.snd','player_music/sound/song12_shorn_flourish05.snd','player_music/sound/song12_shorn_flourish06.snd','player_music/sound/song12_shorn_flourish07.snd','player_music/sound/song12_shorn_flourish08.snd','player_music/sound/song12_shorn_intro.snd','player_music/sound/song12_shorn_outro.snd',121),
 ('funk',6,'startMusic+funk','fizz','	',0,40,6.4,866729052,0,13,10,5,'healing_music_ability',60,'player_music/sound/song12_khorn_main.snd','player_music/sound/song12_khorn_flourish01.snd','player_music/sound/song12_khorn_flourish02.snd','player_music/sound/song12_khorn_flourish03.snd','player_music/sound/song12_khorn_flourish04.snd','player_music/sound/song12_khorn_flourish05.snd','player_music/sound/song12_khorn_flourish06.snd','player_music/sound/song12_khorn_flourish07.snd','player_music/sound/song12_khorn_flourish08.snd','player_music/sound/song12_khorn_intro.snd','player_music/sound/song12_khorn_outro.snd',122),
 ('funk',3,'startMusic+funk','fanfar','',0,40,6.4,866729052,0,13,10,5,'healing_music_ability',65,'player_music/sound/song12_shorn_main.snd','player_music/sound/song12_shorn_flourish01.snd','player_music/sound/song12_shorn_flourish02.snd','player_music/sound/song12_shorn_flourish03.snd','player_music/sound/song12_shorn_flourish04.snd','player_music/sound/song12_shorn_flourish05.snd','player_music/sound/song12_shorn_flourish06.snd','player_music/sound/song12_shorn_flourish07.snd','player_music/sound/song12_shorn_flourish08.snd','player_music/sound/song12_shorn_intro.snd','player_music/sound/song12_shorn_outro.snd',123),
 ('funk',5,'startMusic+funk','kloohorn','',0,40,6.4,866729052,0,13,10,5,'healing_music_ability',65,'player_music/sound/song12_khorn_main.snd','player_music/sound/song12_khorn_flourish01.snd','player_music/sound/song12_khorn_flourish02.snd','player_music/sound/song12_khorn_flourish03.snd','player_music/sound/song12_khorn_flourish04.snd','player_music/sound/song12_khorn_flourish05.snd','player_music/sound/song12_khorn_flourish06.snd','player_music/sound/song12_khorn_flourish07.snd','player_music/sound/song12_khorn_flourish08.snd','player_music/sound/song12_khorn_intro.snd','player_music/sound/song12_khorn_outro.snd',124),
 ('funk',10,'startMusic+funk','mandoviol','',0,40,6.4,866729052,0,13,10,5,'healing_music_ability',70,'player_music/sound/song12_mand_main.snd','player_music/sound/song12_mand_flourish01.snd','player_music/sound/song12_mand_flourish02.snd','player_music/sound/song12_mand_flourish03.snd','player_music/sound/song12_mand_flourish04.snd','player_music/sound/song12_mand_flourish05.snd','player_music/sound/song12_mand_flourish06.snd','player_music/sound/song12_mand_flourish07.snd','player_music/sound/song12_mand_flourish08.snd','player_music/sound/song12_mand_intro.snd','player_music/sound/song12_mand_outro.snd',125),
 ('funk',1,'startMusic+funk','traz','',0,40,6.4,866729052,0,13,10,5,'healing_music_ability',70,'player_music/sound/song12_shorn_main.snd','player_music/sound/song12_shorn_flourish01.snd','player_music/sound/song12_shorn_flourish02.snd','player_music/sound/song12_shorn_flourish03.snd','player_music/sound/song12_shorn_flourish04.snd','player_music/sound/song12_shorn_flourish05.snd','player_music/sound/song12_shorn_flourish06.snd','player_music/sound/song12_shorn_flourish07.snd','player_music/sound/song12_shorn_flourish08.snd','player_music/sound/song12_shorn_intro.snd','player_music/sound/song12_shorn_outro.snd',126),
 ('funk',7,'startMusic+funk','bandfill','',0,44,6.4,866729052,0,13,10,5,'healing_music_ability',70,'player_music/sound/song12_drum_main.snd','player_music/sound/song12_drum_flourish01.snd','player_music/sound/song12_drum_flourish02.snd','player_music/sound/song12_drum_flourish03.snd','player_music/sound/song12_drum_flourish04.snd','player_music/sound/song12_drum_flourish05.snd','player_music/sound/song12_drum_flourish06.snd','player_music/sound/song12_drum_flourish07.snd','player_music/sound/song12_drum_flourish08.snd','player_music/sound/song12_drum_intro.snd','player_music/sound/song12_drum_outro.snd',127),
 ('funk',4,'startMusic+funk','flutedroopy','',0,44,6.4,866729052,0,13,10,6,'healing_music_ability',65,'player_music/sound/song12_khorn_main.snd','player_music/sound/song12_khorn_flourish01.snd','player_music/sound/song12_khorn_flourish02.snd','player_music/sound/song12_khorn_flourish03.snd','player_music/sound/song12_khorn_flourish04.snd','player_music/sound/song12_khorn_flourish05.snd','player_music/sound/song12_khorn_flourish06.snd','player_music/sound/song12_khorn_flourish07.snd','player_music/sound/song12_khorn_flourish08.snd','player_music/sound/song12_khorn_intro.snd','player_music/sound/song12_khorn_outro.snd',128),
 ('funk',8,'startMusic+funk','omnibox','',0,48,6.4,866729052,0,17,12,6,'healing_music_ability',65,'player_music/sound/song12_drum_main.snd','player_music/sound/song12_drum_flourish01.snd','player_music/sound/song12_drum_flourish02.snd','player_music/sound/song12_drum_flourish03.snd','player_music/sound/song12_drum_flourish04.snd','player_music/sound/song12_drum_flourish05.snd','player_music/sound/song12_drum_flourish06.snd','player_music/sound/song12_drum_flourish07.snd','player_music/sound/song12_drum_flourish08.snd','player_music/sound/song12_drum_intro.snd','player_music/sound/song12_drum_outro.snd',129),
 ('funk',9,'startMusic+funk','nalargon','',0,48,6.4,866729052,0,20,14,7,'healing_music_ability',75,'player_music/sound/song12_nlrg_main.snd','player_music/sound/song12_nlrg_flourish01.snd','player_music/sound/song12_nlrg_flourish02.snd','player_music/sound/song12_nlrg_flourish03.snd','player_music/sound/song12_nlrg_flourish04.snd','player_music/sound/song12_nlrg_flourish05.snd','player_music/sound/song12_nlrg_flourish06.snd','player_music/sound/song12_nlrg_flourish07.snd','player_music/sound/song12_nlrg_flourish08.snd','player_music/sound/song12_nlrg_intro.snd','player_music/sound/song12_nlrg_outro.snd',130),
 ('basic',0,'','','startDance+basic',1,28,10,-1788534963,0,4,4,2,'healing_dance_ability',5,'','','','','','','','','','','',131),
 ('rhythmic',0,'','','startDance+rhythmic',3,28,10,-1788534963,0,4,4,2,'healing_dance_ability',5,'','','','','','','','','','','',132),
 ('basic2',0,'','','startDance+basic2',2,32,10,-1788534963,0,6,6,3,'healing_dance_ability',10,'','','','','','','','','','','',133),
 ('rhythmic2',0,'','','startDance+rhythmic2',4,32,10,-1788534963,0,8,6,3,'healing_dance_ability',15,'','','','','','','','','','','',134),
 ('footloose',0,'','','startDance+footloose',15,36,10,-1788534963,0,12,6,3,'healing_dance_ability',20,'','','','','','','','','','','',135),
 ('formal',0,'','','startDance+formal',17,36,10,-1788534963,0,14,8,4,'healing_dance_ability',30,'','','','','','','','','','','',136),
 ('footloose2',0,'','','startDance+footloose2',16,40,10,-1788534963,0,18,8,4,'healing_dance_ability',40,'','','','','','','','','','','',137),
 ('formal2',0,'','','startDance+formal2',18,40,10,-1788534963,0,18,8,4,'healing_dance_ability',40,'','','','','','','','','','','',138),
 ('popular',0,'','','startDance+popular',9,40,10,-1788534963,0,18,10,5,'healing_dance_ability',50,'','','','','','','','','','','',139),
 ('poplock',0,'','','startDance+poplock',13,40,10,-1788534963,0,18,10,5,'healing_dance_ability',50,'','','','','','','','','','','',140),
 ('popular2',0,'','','startDance+popular2',10,40,10,-1788534963,0,22,10,5,'healing_dance_ability',60,'','','','','','','','','','','',141),
 ('poplock2',0,'','','startDance+poplock2',14,44,10,-1788534963,0,26,10,5,'healing_dance_ability',70,'','','','','','','','','','','',142),
 ('lyrical',0,'','','startDance+lyrical',11,44,10,-1788534963,0,30,10,6,'healing_dance_ability',80,'','','','','','','','','','','',143),
 ('exotic',0,'','','startDance+exotic',5,48,10,-1788534963,0,34,10,6,'healing_dance_ability',90,'','','','','','','','','','','',144),
 ('exotic2',0,'','','startDance+exotic2',6,48,10,-1788534963,0,34,12,6,'healing_dance_ability',90,'','','','','','','','','','','',145),
 ('lyrical2',0,'','','startDance+lyrical2',12,48,10,-1788534963,0,40,12,7,'healing_dance_ability',100,'','','','','','','','','','','',146),
 ('exotic3',0,'','','startDance+exotic3',7,48,10,-1788534963,0,40,12,7,'healing_dance_ability',100,'','','','','','','','','','','',147),
 ('exotic4',0,'','','startDance+exotic4',8,48,10,-1788534963,0,40,14,7,'healing_dance_ability',100,'','','','','','','','','','','',148),
 ('theatrical',0,'','','startDance+theatrical',21,36,10.25,-1788534963,0,12,6,3,'healing_dance_ability',50,'','','','','','','','','','','',149),
 ('theatrical2',0,'','','startDance+theatrical2',22,40,13.1,-1788534963,0,18,8,4,'healing_dance_ability',70,'','','','','','','','','','','',150),
 ('breakdance',0,'','','startDance+breakdance',29,40,10,-1788534963,0,22,10,5,'healing_dance_ability',60,'','','','','','','','','','','',151),
 ('breakdance2',0,'','','startDance+breakdance2',30,44,10,-1788534963,0,26,10,5,'healing_dance_ability',70,'','','','','','','','','','','',152),
 ('tumble',0,'','','startDance+tumble',31,44,10,-1788534963,0,30,10,6,'healing_dance_ability',80,'','','','','','','','','','','',153),
 ('tumble2',0,'','','startDance+tumble2',32,48,10,-1788534963,0,34,10,6,'healing_dance_ability',90,'','','','','','','','','','','',154);
UNLOCK TABLES;
/*!40000 ALTER TABLE `performance` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`performance_perform_effect`
--

DROP TABLE IF EXISTS `swgemu`.`performance_perform_effect`;
CREATE TABLE  `swgemu`.`performance_perform_effect` (
  `effectName` varchar(14) DEFAULT NULL,
  `performanceType` varchar(11) DEFAULT NULL,
  `requiredSkillModValue` int(10) unsigned DEFAULT NULL,
  `requiredPerforming` tinyint(1) DEFAULT NULL,
  `targetType` varchar(10) DEFAULT NULL,
  `effectDuration` float DEFAULT NULL,
  `effectActionCost` int(10) unsigned DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`performance_perform_effect`
--

/*!40000 ALTER TABLE `performance_perform_effect` DISABLE KEYS */;
LOCK TABLES `performance_perform_effect` WRITE;
INSERT INTO `swgemu`.`performance_perform_effect` VALUES  ('Dazzle1','music,dance',10,1,'self',5,30),
 ('Dazzle2','music,dance',30,1,'self',5,60),
 ('Dazzle3','music,dance',75,1,'self',5,90),
 ('Distract1','dance',20,1,'self',2,30),
 ('Distract2','dance',50,1,'self',5,60),
 ('Distract3','dance',75,1,'self',5,90),
 ('SpotLight1','music,dance',10,1,'self',2,30),
 ('SpotLight2','music,dance',20,1,'self',2,60),
 ('SpotLight3','music,dance',30,1,'self',2,90),
 ('ColorLights1','music,dance',10,1,'self',2,30),
 ('ColorLights2','music,dance',20,1,'self',2,60),
 ('ColorLights3','music,dance',50,1,'self',2,90),
 ('SmokeBomb1','dance',30,1,'stationary',5,30),
 ('SmokeBomb2','dance',50,1,'stationary',5,60),
 ('SmokeBomb3','dance',75,1,'stationary',5,90),
 ('FireJets1','music',20,1,'stationary',5,30),
 ('FireJets2','music',50,1,'stationary',5,60),
 ('FireJets3','music',75,1,'stationary',5,90),
 ('Ventriloquism1','music',30,1,'target',10,30),
 ('Ventriloquism2','music',50,1,'target',10,60),
 ('Ventriloquism3','music',75,1,'target',10,90);
UNLOCK TABLES;
/*!40000 ALTER TABLE `performance_perform_effect` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`performance_performance`
--

DROP TABLE IF EXISTS `swgemu`.`performance_performance`;
CREATE TABLE  `swgemu`.`performance_performance` (
  `performanceName` varchar(11) DEFAULT NULL,
  `instrumentAudioId` int(10) unsigned DEFAULT NULL,
  `requiredSong` varchar(21) DEFAULT NULL,
  `requiredInstrument` varchar(11) DEFAULT NULL,
  `requiredDance` varchar(22) DEFAULT NULL,
  `danceVisualId` int(10) unsigned DEFAULT NULL,
  `actionPointsPerLoop` int(10) unsigned DEFAULT NULL,
  `loopDuration` float DEFAULT NULL,
  `type` int(11) DEFAULT NULL,
  `baseXp` int(10) unsigned DEFAULT NULL,
  `flourishXpMod` int(10) unsigned DEFAULT NULL,
  `healMindWound` int(10) unsigned DEFAULT NULL,
  `healShockWound` int(10) unsigned DEFAULT NULL,
  `requiredSkillMod` varchar(21) DEFAULT NULL,
  `requiredSkillModValue` int(10) unsigned DEFAULT NULL,
  `mainloop` varchar(40) DEFAULT NULL,
  `flourish1` varchar(46) DEFAULT NULL,
  `flourish2` varchar(46) DEFAULT NULL,
  `flourish3` varchar(46) DEFAULT NULL,
  `flourish4` varchar(46) DEFAULT NULL,
  `flourish5` varchar(46) DEFAULT NULL,
  `flourish6` varchar(46) DEFAULT NULL,
  `flourish7` varchar(46) DEFAULT NULL,
  `flourish8` varchar(46) DEFAULT NULL,
  `intro` varchar(41) DEFAULT NULL,
  `outro` varchar(41) DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`performance_performance`
--

/*!40000 ALTER TABLE `performance_performance` DISABLE KEYS */;
LOCK TABLES `performance_performance` WRITE;
INSERT INTO `swgemu`.`performance_performance` VALUES  ('starwars1',2,'startMusic+starwars1','slitherhorn',' ',0,28,5,866729052,0,2,4,2,'healing_music_ability',5,'player_music/sound/song04_shorn_main.snd','player_music/sound/song04_shorn_flourish01.snd','player_music/sound/song04_shorn_flourish02.snd','player_music/sound/song04_shorn_flourish03.snd','player_music/sound/song04_shorn_flourish04.snd','player_music/sound/song04_shorn_flourish05.snd','player_music/sound/song04_shorn_flourish06.snd','player_music/sound/song04_shorn_flourish07.snd','player_music/sound/song04_shorn_flourish08.snd','player_music/sound/song04_shorn_intro.snd','player_music/sound/song04_shorn_outro.snd'),
 ('starwars1',6,'startMusic+starwars1','fizz',' ',0,32,5,866729052,0,3,6,3,'healing_music_ability',5,'player_music/sound/song04_khorn_main.snd','player_music/sound/song04_khorn_flourish01.snd','player_music/sound/song04_khorn_flourish02.snd','player_music/sound/song04_khorn_flourish03.snd','player_music/sound/song04_khorn_flourish04.snd','player_music/sound/song04_khorn_flourish05.snd','player_music/sound/song04_khorn_flourish06.snd','player_music/sound/song04_khorn_flourish07.snd','player_music/sound/song04_khorn_flourish08.snd','player_music/sound/song04_khorn_intro.snd','player_music/sound/song04_khorn_outro.snd'),
 ('starwars1',3,'startMusic+starwars1','fanfar',' ',0,36,5,866729052,0,6,6,3,'healing_music_ability',10,'player_music/sound/song04_shorn_main.snd','player_music/sound/song04_shorn_flourish01.snd','player_music/sound/song04_shorn_flourish02.snd','player_music/sound/song04_shorn_flourish03.snd','player_music/sound/song04_shorn_flourish04.snd','player_music/sound/song04_shorn_flourish05.snd','player_music/sound/song04_shorn_flourish06.snd','player_music/sound/song04_shorn_flourish07.snd','player_music/sound/song04_shorn_flourish08.snd','player_music/sound/song04_shorn_intro.snd','player_music/sound/song04_shorn_outro.snd'),
 ('starwars1',5,'startMusic+starwars1','kloohorn',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',10,'player_music/sound/song04_khorn_main.snd','player_music/sound/song04_khorn_flourish01.snd','player_music/sound/song04_khorn_flourish02.snd','player_music/sound/song04_khorn_flourish03.snd','player_music/sound/song04_khorn_flourish04.snd','player_music/sound/song04_khorn_flourish05.snd','player_music/sound/song04_khorn_flourish06.snd','player_music/sound/song04_khorn_flourish07.snd','player_music/sound/song04_khorn_flourish08.snd','player_music/sound/song04_khorn_intro.snd','player_music/sound/song04_khorn_outro.snd'),
 ('starwars1',10,'startMusic+starwars1','mandoviol',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',15,'player_music/sound/song04_mand_main.snd','player_music/sound/song04_mand_flourish01.snd','player_music/sound/song04_mand_flourish02.snd','player_music/sound/song04_mand_flourish03.snd','player_music/sound/song04_mand_flourish04.snd','player_music/sound/song04_mand_flourish05.snd','player_music/sound/song04_mand_flourish06.snd','player_music/sound/song04_mand_flourish07.snd','player_music/sound/song04_mand_flourish08.snd','player_music/sound/song04_mand_intro.snd','player_music/sound/song04_mand_outro.snd'),
 ('starwars1',1,'startMusic+starwars1','traz',' ',0,40,5,866729052,0,9,10,5,'healing_music_ability',15,'player_music/sound/song04_shorn_main.snd','player_music/sound/song04_shorn_flourish01.snd','player_music/sound/song04_shorn_flourish02.snd','player_music/sound/song04_shorn_flourish03.snd','player_music/sound/song04_shorn_flourish04.snd','player_music/sound/song04_shorn_flourish05.snd','player_music/sound/song04_shorn_flourish06.snd','player_music/sound/song04_shorn_flourish07.snd','player_music/sound/song04_shorn_flourish08.snd','player_music/sound/song04_shorn_intro.snd','player_music/sound/song04_shorn_outro.snd'),
 ('starwars1',7,'startMusic+starwars1','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',15,'player_music/sound/song04_drum_main.snd','player_music/sound/song04_drum_flourish01.snd','player_music/sound/song04_drum_flourish02.snd','player_music/sound/song04_drum_flourish03.snd','player_music/sound/song04_drum_flourish04.snd','player_music/sound/song04_drum_flourish05.snd','player_music/sound/song04_drum_flourish06.snd','player_music/sound/song04_drum_flourish07.snd','player_music/sound/song04_drum_flourish08.snd','player_music/sound/song04_drum_intro.snd','player_music/sound/song04_drum_outro.snd'),
 ('starwars1',4,'startMusic+starwars1','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',10,'player_music/sound/song04_khorn_main.snd','player_music/sound/song04_khorn_flourish01.snd','player_music/sound/song04_khorn_flourish02.snd','player_music/sound/song04_khorn_flourish03.snd','player_music/sound/song04_khorn_flourish04.snd','player_music/sound/song04_khorn_flourish05.snd','player_music/sound/song04_khorn_flourish06.snd','player_music/sound/song04_khorn_flourish07.snd','player_music/sound/song04_khorn_flourish08.snd','player_music/sound/song04_khorn_intro.snd','player_music/sound/song04_khorn_outro.snd'),
 ('starwars1',8,'startMusic+starwars1','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',10,'player_music/sound/song04_drum_main.snd','player_music/sound/song04_drum_flourish01.snd','player_music/sound/song04_drum_flourish02.snd','player_music/sound/song04_drum_flourish03.snd','player_music/sound/song04_drum_flourish04.snd','player_music/sound/song04_drum_flourish05.snd','player_music/sound/song04_drum_flourish06.snd','player_music/sound/song04_drum_flourish07.snd','player_music/sound/song04_drum_flourish08.snd','player_music/sound/song04_drum_intro.snd','player_music/sound/song04_drum_outro.snd'),
 ('starwars1',9,'startMusic+starwars1','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',20,'player_music/sound/song04_nlrg_main.snd','player_music/sound/song04_nlrg_flourish01.snd','player_music/sound/song04_nlrg_flourish02.snd','player_music/sound/song04_nlrg_flourish03.snd','player_music/sound/song04_nlrg_flourish04.snd','player_music/sound/song04_nlrg_flourish05.snd','player_music/sound/song04_nlrg_flourish06.snd','player_music/sound/song04_nlrg_flourish07.snd','player_music/sound/song04_nlrg_flourish08.snd','player_music/sound/song04_nlrg_intro.snd','player_music/sound/song04_nlrg_outro.snd'),
 ('rock',2,'startMusic+rock','slitherhorn',' ',0,32,5,866729052,0,3,6,3,'healing_music_ability',10,'player_music/sound/song01_shorn_main.snd','player_music/sound/song01_shorn_flourish01.snd','player_music/sound/song01_shorn_flourish02.snd','player_music/sound/song01_shorn_flourish03.snd','player_music/sound/song01_shorn_flourish04.snd','player_music/sound/song01_shorn_flourish05.snd','player_music/sound/song01_shorn_flourish06.snd','player_music/sound/song01_shorn_flourish07.snd','player_music/sound/song01_shorn_flourish08.snd','player_music/sound/song01_shorn_intro.snd','player_music/sound/song01_shorn_outro.snd'),
 ('rock',6,'startMusic+rock','fizz',' ',0,32,5,866729052,0,3,6,3,'healing_music_ability',10,'player_music/sound/song01_khorn_main.snd','player_music/sound/song01_khorn_flourish01.snd','player_music/sound/song01_khorn_flourish02.snd','player_music/sound/song01_khorn_flourish03.snd','player_music/sound/song01_khorn_flourish04.snd','player_music/sound/song01_khorn_flourish05.snd','player_music/sound/song01_khorn_flourish06.snd','player_music/sound/song01_khorn_flourish07.snd','player_music/sound/song01_khorn_flourish08.snd','player_music/sound/song01_khorn_intro.snd','player_music/sound/song01_khorn_outro.snd'),
 ('rock',3,'startMusic+rock','fanfar',' ',0,36,5,866729052,0,6,6,3,'healing_music_ability',15,'player_music/sound/song01_shorn_main.snd','player_music/sound/song01_shorn_flourish01.snd','player_music/sound/song01_shorn_flourish02.snd','player_music/sound/song01_shorn_flourish03.snd','player_music/sound/song01_shorn_flourish04.snd','player_music/sound/song01_shorn_flourish05.snd','player_music/sound/song01_shorn_flourish06.snd','player_music/sound/song01_shorn_flourish07.snd','player_music/sound/song01_shorn_flourish08.snd','player_music/sound/song01_shorn_intro.snd','player_music/sound/song01_shorn_outro.snd'),
 ('rock',5,'startMusic+rock','kloohorn',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',15,'player_music/sound/song01_khorn_main.snd','player_music/sound/song01_khorn_flourish01.snd','player_music/sound/song01_khorn_flourish02.snd','player_music/sound/song01_khorn_flourish03.snd','player_music/sound/song01_khorn_flourish04.snd','player_music/sound/song01_khorn_flourish05.snd','player_music/sound/song01_khorn_flourish06.snd','player_music/sound/song01_khorn_flourish07.snd','player_music/sound/song01_khorn_flourish08.snd','player_music/sound/song01_khorn_intro.snd','player_music/sound/song01_khorn_outro.snd'),
 ('rock',10,'startMusic+rock','mandoviol',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',20,'player_music/sound/song01_mand_main.snd','player_music/sound/song01_mand_flourish01.snd','player_music/sound/song01_mand_flourish02.snd','player_music/sound/song01_mand_flourish03.snd','player_music/sound/song01_mand_flourish04.snd','player_music/sound/song01_mand_flourish05.snd','player_music/sound/song01_mand_flourish06.snd','player_music/sound/song01_mand_flourish07.snd','player_music/sound/song01_mand_flourish08.snd','player_music/sound/song01_mand_intro.snd','player_music/sound/song01_mand_outro.snd'),
 ('rock',1,'startMusic+rock','traz',' ',0,40,5,866729052,0,9,10,5,'healing_music_ability',20,'player_music/sound/song01_shorn_main.snd','player_music/sound/song01_shorn_flourish01.snd','player_music/sound/song01_shorn_flourish02.snd','player_music/sound/song01_shorn_flourish03.snd','player_music/sound/song01_shorn_flourish04.snd','player_music/sound/song01_shorn_flourish05.snd','player_music/sound/song01_shorn_flourish06.snd','player_music/sound/song01_shorn_flourish07.snd','player_music/sound/song01_shorn_flourish08.snd','player_music/sound/song01_shorn_intro.snd','player_music/sound/song01_shorn_outro.snd'),
 ('rock',7,'startMusic+rock','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',20,'player_music/sound/song01_drum_main.snd','player_music/sound/song01_drum_flourish01.snd','player_music/sound/song01_drum_flourish02.snd','player_music/sound/song01_drum_flourish03.snd','player_music/sound/song01_drum_flourish04.snd','player_music/sound/song01_drum_flourish05.snd','player_music/sound/song01_drum_flourish06.snd','player_music/sound/song01_drum_flourish07.snd','player_music/sound/song01_drum_flourish08.snd','player_music/sound/song01_drum_intro.snd','player_music/sound/song01_drum_outro.snd'),
 ('rock',4,'startMusic+rock','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',15,'player_music/sound/song01_khorn_main.snd','player_music/sound/song01_khorn_flourish01.snd','player_music/sound/song01_khorn_flourish02.snd','player_music/sound/song01_khorn_flourish03.snd','player_music/sound/song01_khorn_flourish04.snd','player_music/sound/song01_khorn_flourish05.snd','player_music/sound/song01_khorn_flourish06.snd','player_music/sound/song01_khorn_flourish07.snd','player_music/sound/song01_khorn_flourish08.snd','player_music/sound/song01_khorn_intro.snd','player_music/sound/song01_khorn_outro.snd'),
 ('rock',8,'startMusic+rock','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',15,'player_music/sound/song01_drum_main.snd','player_music/sound/song01_drum_flourish01.snd','player_music/sound/song01_drum_flourish02.snd','player_music/sound/song01_drum_flourish03.snd','player_music/sound/song01_drum_flourish04.snd','player_music/sound/song01_drum_flourish05.snd','player_music/sound/song01_drum_flourish06.snd','player_music/sound/song01_drum_flourish07.snd','player_music/sound/song01_drum_flourish08.snd','player_music/sound/song01_drum_intro.snd','player_music/sound/song01_drum_outro.snd'),
 ('rock',9,'startMusic+rock','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',25,'player_music/sound/song01_nlrg_main.snd','player_music/sound/song01_nlrg_flourish01.snd','player_music/sound/song01_nlrg_flourish02.snd','player_music/sound/song01_nlrg_flourish03.snd','player_music/sound/song01_nlrg_flourish04.snd','player_music/sound/song01_nlrg_flourish05.snd','player_music/sound/song01_nlrg_flourish06.snd','player_music/sound/song01_nlrg_flourish07.snd','player_music/sound/song01_nlrg_flourish08.snd','player_music/sound/song01_nlrg_intro.snd','player_music/sound/song01_nlrg_outro.snd'),
 ('starwars2',2,'startMusic+starwars2','slitherhorn',' ',0,32,5,866729052,0,4,6,3,'healing_music_ability',20,'player_music/sound/song05_shorn_main.snd','player_music/sound/song05_shorn_flourish01.snd','player_music/sound/song05_shorn_flourish02.snd','player_music/sound/song05_shorn_flourish03.snd','player_music/sound/song05_shorn_flourish04.snd','player_music/sound/song05_shorn_flourish05.snd','player_music/sound/song05_shorn_flourish06.snd','player_music/sound/song05_shorn_flourish07.snd','player_music/sound/song05_shorn_flourish08.snd','player_music/sound/song05_shorn_intro.snd','player_music/sound/song05_shorn_outro.snd'),
 ('starwars2',6,'startMusic+starwars2','fizz',' ',0,32,5,866729052,0,4,6,3,'healing_music_ability',20,'player_music/sound/song05_khorn_main.snd','player_music/sound/song05_khorn_flourish01.snd','player_music/sound/song05_khorn_flourish02.snd','player_music/sound/song05_khorn_flourish03.snd','player_music/sound/song05_khorn_flourish04.snd','player_music/sound/song05_khorn_flourish05.snd','player_music/sound/song05_khorn_flourish06.snd','player_music/sound/song05_khorn_flourish07.snd','player_music/sound/song05_khorn_flourish08.snd','player_music/sound/song05_khorn_intro.snd','player_music/sound/song05_khorn_outro.snd'),
 ('starwars2',3,'startMusic+starwars2','fanfar',' ',0,36,5,866729052,0,6,6,3,'healing_music_ability',25,'player_music/sound/song05_shorn_main.snd','player_music/sound/song05_shorn_flourish01.snd','player_music/sound/song05_shorn_flourish02.snd','player_music/sound/song05_shorn_flourish03.snd','player_music/sound/song05_shorn_flourish04.snd','player_music/sound/song05_shorn_flourish05.snd','player_music/sound/song05_shorn_flourish06.snd','player_music/sound/song05_shorn_flourish07.snd','player_music/sound/song05_shorn_flourish08.snd','player_music/sound/song05_shorn_intro.snd','player_music/sound/song05_shorn_outro.snd'),
 ('starwars2',5,'startMusic+starwars2','kloohorn',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',25,'player_music/sound/song05_khorn_main.snd','player_music/sound/song05_khorn_flourish01.snd','player_music/sound/song05_khorn_flourish02.snd','player_music/sound/song05_khorn_flourish03.snd','player_music/sound/song05_khorn_flourish04.snd','player_music/sound/song05_khorn_flourish05.snd','player_music/sound/song05_khorn_flourish06.snd','player_music/sound/song05_khorn_flourish07.snd','player_music/sound/song05_khorn_flourish08.snd','player_music/sound/song05_khorn_intro.snd','player_music/sound/song05_khorn_outro.snd'),
 ('starwars2',10,'startMusic+starwars2','mandoviol',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',30,'player_music/sound/song05_mand_main.snd','player_music/sound/song05_mand_flourish01.snd','player_music/sound/song05_mand_flourish02.snd','player_music/sound/song05_mand_flourish03.snd','player_music/sound/song05_mand_flourish04.snd','player_music/sound/song05_mand_flourish05.snd','player_music/sound/song05_mand_flourish06.snd','player_music/sound/song05_mand_flourish07.snd','player_music/sound/song05_mand_flourish08.snd','player_music/sound/song05_mand_intro.snd','player_music/sound/song05_mand_outro.snd'),
 ('starwars2',1,'startMusic+starwars2','traz',' ',0,40,5,866729052,0,9,10,5,'healing_music_ability',30,'player_music/sound/song05_shorn_main.snd','player_music/sound/song05_shorn_flourish01.snd','player_music/sound/song05_shorn_flourish02.snd','player_music/sound/song05_shorn_flourish03.snd','player_music/sound/song05_shorn_flourish04.snd','player_music/sound/song05_shorn_flourish05.snd','player_music/sound/song05_shorn_flourish06.snd','player_music/sound/song05_shorn_flourish07.snd','player_music/sound/song05_shorn_flourish08.snd','player_music/sound/song05_shorn_intro.snd','player_music/sound/song05_shorn_outro.snd'),
 ('starwars2',7,'startMusic+starwars2','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',30,'player_music/sound/song05_drum_main.snd','player_music/sound/song05_drum_flourish01.snd','player_music/sound/song05_drum_flourish02.snd','player_music/sound/song05_drum_flourish03.snd','player_music/sound/song05_drum_flourish04.snd','player_music/sound/song05_drum_flourish05.snd','player_music/sound/song05_drum_flourish06.snd','player_music/sound/song05_drum_flourish07.snd','player_music/sound/song05_drum_flourish08.snd','player_music/sound/song05_drum_intro.snd','player_music/sound/song05_drum_outro.snd'),
 ('starwars2',4,'startMusic+starwars2','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',25,'player_music/sound/song05_khorn_main.snd','player_music/sound/song05_khorn_flourish01.snd','player_music/sound/song05_khorn_flourish02.snd','player_music/sound/song05_khorn_flourish03.snd','player_music/sound/song05_khorn_flourish04.snd','player_music/sound/song05_khorn_flourish05.snd','player_music/sound/song05_khorn_flourish06.snd','player_music/sound/song05_khorn_flourish07.snd','player_music/sound/song05_khorn_flourish08.snd','player_music/sound/song05_khorn_intro.snd','player_music/sound/song05_khorn_outro.snd'),
 ('starwars2',8,'startMusic+starwars2','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',25,'player_music/sound/song05_drum_main.snd','player_music/sound/song05_drum_flourish01.snd','player_music/sound/song05_drum_flourish02.snd','player_music/sound/song05_drum_flourish03.snd','player_music/sound/song05_drum_flourish04.snd','player_music/sound/song05_drum_flourish05.snd','player_music/sound/song05_drum_flourish06.snd','player_music/sound/song05_drum_flourish07.snd','player_music/sound/song05_drum_flourish08.snd','player_music/sound/song05_drum_intro.snd','player_music/sound/song05_drum_outro.snd'),
 ('starwars2',9,'startMusic+starwars2','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',35,'player_music/sound/song05_nlrg_main.snd','player_music/sound/song05_nlrg_flourish01.snd','player_music/sound/song05_nlrg_flourish02.snd','player_music/sound/song05_nlrg_flourish03.snd','player_music/sound/song05_nlrg_flourish04.snd','player_music/sound/song05_nlrg_flourish05.snd','player_music/sound/song05_nlrg_flourish06.snd','player_music/sound/song05_nlrg_flourish07.snd','player_music/sound/song05_nlrg_flourish08.snd','player_music/sound/song05_nlrg_intro.snd','player_music/sound/song05_nlrg_outro.snd'),
 ('folk',2,'startMusic+folk','slitherhorn',' ',0,36,5,866729052,0,6,6,3,'healing_music_ability',30,'player_music/sound/song07_shorn_main.snd','player_music/sound/song07_shorn_flourish01.snd','player_music/sound/song07_shorn_flourish02.snd','player_music/sound/song07_shorn_flourish03.snd','player_music/sound/song07_shorn_flourish04.snd','player_music/sound/song07_shorn_flourish05.snd','player_music/sound/song07_shorn_flourish06.snd','player_music/sound/song07_shorn_flourish07.snd','player_music/sound/song07_shorn_flourish08.snd','player_music/sound/song07_shorn_intro.snd','player_music/sound/song07_shorn_outro.snd'),
 ('folk',6,'startMusic+folk','fizz',' ',0,36,5,866729052,0,6,6,3,'healing_music_ability',30,'player_music/sound/song07_khorn_main.snd','player_music/sound/song07_khorn_flourish01.snd','player_music/sound/song07_khorn_flourish02.snd','player_music/sound/song07_khorn_flourish03.snd','player_music/sound/song07_khorn_flourish04.snd','player_music/sound/song07_khorn_flourish05.snd','player_music/sound/song07_khorn_flourish06.snd','player_music/sound/song07_khorn_flourish07.snd','player_music/sound/song07_khorn_flourish08.snd','player_music/sound/song07_khorn_intro.snd','player_music/sound/song07_khorn_outro.snd'),
 ('folk',3,'startMusic+folk','fanfar',' ',0,36,5,866729052,0,6,6,3,'healing_music_ability',35,'player_music/sound/song07_shorn_main.snd','player_music/sound/song07_shorn_flourish01.snd','player_music/sound/song07_shorn_flourish02.snd','player_music/sound/song07_shorn_flourish03.snd','player_music/sound/song07_shorn_flourish04.snd','player_music/sound/song07_shorn_flourish05.snd','player_music/sound/song07_shorn_flourish06.snd','player_music/sound/song07_shorn_flourish07.snd','player_music/sound/song07_shorn_flourish08.snd','player_music/sound/song07_shorn_intro.snd','player_music/sound/song07_shorn_outro.snd'),
 ('folk',5,'startMusic+folk','kloohorn',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',35,'player_music/sound/song07_khorn_main.snd','player_music/sound/song07_khorn_flourish01.snd','player_music/sound/song07_khorn_flourish02.snd','player_music/sound/song07_khorn_flourish03.snd','player_music/sound/song07_khorn_flourish04.snd','player_music/sound/song07_khorn_flourish05.snd','player_music/sound/song07_khorn_flourish06.snd','player_music/sound/song07_khorn_flourish07.snd','player_music/sound/song07_khorn_flourish08.snd','player_music/sound/song07_khorn_intro.snd','player_music/sound/song07_khorn_outro.snd'),
 ('folk',10,'startMusic+folk','mandoviol',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',35,'player_music/sound/song07_mand_main.snd','player_music/sound/song07_mand_flourish01.snd','player_music/sound/song07_mand_flourish02.snd','player_music/sound/song07_mand_flourish03.snd','player_music/sound/song07_mand_flourish04.snd','player_music/sound/song07_mand_flourish05.snd','player_music/sound/song07_mand_flourish06.snd','player_music/sound/song07_mand_flourish07.snd','player_music/sound/song07_mand_flourish08.snd','player_music/sound/song07_mand_intro.snd','player_music/sound/song07_mand_outro.snd'),
 ('folk',1,'startMusic+folk','traz',' ',0,40,5,866729052,0,9,10,5,'healing_music_ability',40,'player_music/sound/song07_shorn_main.snd','player_music/sound/song07_shorn_flourish01.snd','player_music/sound/song07_shorn_flourish02.snd','player_music/sound/song07_shorn_flourish03.snd','player_music/sound/song07_shorn_flourish04.snd','player_music/sound/song07_shorn_flourish05.snd','player_music/sound/song07_shorn_flourish06.snd','player_music/sound/song07_shorn_flourish07.snd','player_music/sound/song07_shorn_flourish08.snd','player_music/sound/song07_shorn_intro.snd','player_music/sound/song07_shorn_outro.snd'),
 ('folk',7,'startMusic+folk','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',40,'player_music/sound/song07_drum_main.snd','player_music/sound/song07_drum_flourish01.snd','player_music/sound/song07_drum_flourish02.snd','player_music/sound/song07_drum_flourish03.snd','player_music/sound/song07_drum_flourish04.snd','player_music/sound/song07_drum_flourish05.snd','player_music/sound/song07_drum_flourish06.snd','player_music/sound/song07_drum_flourish07.snd','player_music/sound/song07_drum_flourish08.snd','player_music/sound/song07_drum_intro.snd','player_music/sound/song07_drum_outro.snd'),
 ('folk',4,'startMusic+folk','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',35,'player_music/sound/song07_khorn_main.snd','player_music/sound/song07_khorn_flourish01.snd','player_music/sound/song07_khorn_flourish02.snd','player_music/sound/song07_khorn_flourish03.snd','player_music/sound/song07_khorn_flourish04.snd','player_music/sound/song07_khorn_flourish05.snd','player_music/sound/song07_khorn_flourish06.snd','player_music/sound/song07_khorn_flourish07.snd','player_music/sound/song07_khorn_flourish08.snd','player_music/sound/song07_khorn_intro.snd','player_music/sound/song07_khorn_outro.snd'),
 ('folk',8,'startMusic+folk','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',35,'player_music/sound/song07_drum_main.snd','player_music/sound/song07_drum_flourish01.snd','player_music/sound/song07_drum_flourish02.snd','player_music/sound/song07_drum_flourish03.snd','player_music/sound/song07_drum_flourish04.snd','player_music/sound/song07_drum_flourish05.snd','player_music/sound/song07_drum_flourish06.snd','player_music/sound/song07_drum_flourish07.snd','player_music/sound/song07_drum_flourish08.snd','player_music/sound/song07_drum_intro.snd','player_music/sound/song07_drum_outro.snd'),
 ('folk',9,'startMusic+folk','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',45,'player_music/sound/song07_nlrg_main.snd','player_music/sound/song07_nlrg_flourish01.snd','player_music/sound/song07_nlrg_flourish02.snd','player_music/sound/song07_nlrg_flourish03.snd','player_music/sound/song07_nlrg_flourish04.snd','player_music/sound/song07_nlrg_flourish05.snd','player_music/sound/song07_nlrg_flourish06.snd','player_music/sound/song07_nlrg_flourish07.snd','player_music/sound/song07_nlrg_flourish08.snd','player_music/sound/song07_nlrg_intro.snd','player_music/sound/song07_nlrg_outro.snd'),
 ('starwars3',2,'startMusic+starwars3','slitherhorn',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song06_shorn_main.snd','player_music/sound/song06_shorn_flourish01.snd','player_music/sound/song06_shorn_flourish02.snd','player_music/sound/song06_shorn_flourish03.snd','player_music/sound/song06_shorn_flourish04.snd','player_music/sound/song06_shorn_flourish05.snd','player_music/sound/song06_shorn_flourish06.snd','player_music/sound/song06_shorn_flourish07.snd','player_music/sound/song06_shorn_flourish08.snd','player_music/sound/song06_shorn_intro.snd','player_music/sound/song06_shorn_outro.snd'),
 ('starwars3',6,'startMusic+starwars3','fizz',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song06_khorn_main.snd','player_music/sound/song06_khorn_flourish01.snd','player_music/sound/song06_khorn_flourish02.snd','player_music/sound/song06_khorn_flourish03.snd','player_music/sound/song06_khorn_flourish04.snd','player_music/sound/song06_khorn_flourish05.snd','player_music/sound/song06_khorn_flourish06.snd','player_music/sound/song06_khorn_flourish07.snd','player_music/sound/song06_khorn_flourish08.snd','player_music/sound/song06_khorn_intro.snd','player_music/sound/song06_khorn_outro.snd'),
 ('starwars3',3,'startMusic+starwars3','fanfar',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song06_shorn_main.snd','player_music/sound/song06_shorn_flourish01.snd','player_music/sound/song06_shorn_flourish02.snd','player_music/sound/song06_shorn_flourish03.snd','player_music/sound/song06_shorn_flourish04.snd','player_music/sound/song06_shorn_flourish05.snd','player_music/sound/song06_shorn_flourish06.snd','player_music/sound/song06_shorn_flourish07.snd','player_music/sound/song06_shorn_flourish08.snd','player_music/sound/song06_shorn_intro.snd','player_music/sound/song06_shorn_outro.snd'),
 ('starwars3',5,'startMusic+starwars3','kloohorn',' ',0,36,5,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song06_khorn_main.snd','player_music/sound/song06_khorn_flourish01.snd','player_music/sound/song06_khorn_flourish02.snd','player_music/sound/song06_khorn_flourish03.snd','player_music/sound/song06_khorn_flourish04.snd','player_music/sound/song06_khorn_flourish05.snd','player_music/sound/song06_khorn_flourish06.snd','player_music/sound/song06_khorn_flourish07.snd','player_music/sound/song06_khorn_flourish08.snd','player_music/sound/song06_khorn_intro.snd','player_music/sound/song06_khorn_outro.snd'),
 ('starwars3',10,'startMusic+starwars3','mandoviol',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song06_mand_main.snd','player_music/sound/song06_mand_flourish01.snd','player_music/sound/song06_mand_flourish02.snd','player_music/sound/song06_mand_flourish03.snd','player_music/sound/song06_mand_flourish04.snd','player_music/sound/song06_mand_flourish05.snd','player_music/sound/song06_mand_flourish06.snd','player_music/sound/song06_mand_flourish07.snd','player_music/sound/song06_mand_flourish08.snd','player_music/sound/song06_mand_intro.snd','player_music/sound/song06_mand_outro.snd'),
 ('starwars3',1,'startMusic+starwars3','traz',' ',0,40,5,866729052,0,9,10,5,'healing_music_ability',50,'player_music/sound/song06_shorn_main.snd','player_music/sound/song06_shorn_flourish01.snd','player_music/sound/song06_shorn_flourish02.snd','player_music/sound/song06_shorn_flourish03.snd','player_music/sound/song06_shorn_flourish04.snd','player_music/sound/song06_shorn_flourish05.snd','player_music/sound/song06_shorn_flourish06.snd','player_music/sound/song06_shorn_flourish07.snd','player_music/sound/song06_shorn_flourish08.snd','player_music/sound/song06_shorn_intro.snd','player_music/sound/song06_shorn_outro.snd'),
 ('starwars3',7,'startMusic+starwars3','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',50,'player_music/sound/song06_drum_main.snd','player_music/sound/song06_drum_flourish01.snd','player_music/sound/song06_drum_flourish02.snd','player_music/sound/song06_drum_flourish03.snd','player_music/sound/song06_drum_flourish04.snd','player_music/sound/song06_drum_flourish05.snd','player_music/sound/song06_drum_flourish06.snd','player_music/sound/song06_drum_flourish07.snd','player_music/sound/song06_drum_flourish08.snd','player_music/sound/song06_drum_intro.snd','player_music/sound/song06_drum_outro.snd'),
 ('starwars3',4,'startMusic+starwars3','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',45,'player_music/sound/song06_khorn_main.snd','player_music/sound/song06_khorn_flourish01.snd','player_music/sound/song06_khorn_flourish02.snd','player_music/sound/song06_khorn_flourish03.snd','player_music/sound/song06_khorn_flourish04.snd','player_music/sound/song06_khorn_flourish05.snd','player_music/sound/song06_khorn_flourish06.snd','player_music/sound/song06_khorn_flourish07.snd','player_music/sound/song06_khorn_flourish08.snd','player_music/sound/song06_khorn_intro.snd','player_music/sound/song06_khorn_outro.snd'),
 ('starwars3',8,'startMusic+starwars3','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',45,'player_music/sound/song06_drum_main.snd','player_music/sound/song06_drum_flourish01.snd','player_music/sound/song06_drum_flourish02.snd','player_music/sound/song06_drum_flourish03.snd','player_music/sound/song06_drum_flourish04.snd','player_music/sound/song06_drum_flourish05.snd','player_music/sound/song06_drum_flourish06.snd','player_music/sound/song06_drum_flourish07.snd','player_music/sound/song06_drum_flourish08.snd','player_music/sound/song06_drum_intro.snd','player_music/sound/song06_drum_outro.snd'),
 ('starwars3',9,'startMusic+starwars3','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',55,'player_music/sound/song06_nlrg_main.snd','player_music/sound/song06_nlrg_flourish01.snd','player_music/sound/song06_nlrg_flourish02.snd','player_music/sound/song06_nlrg_flourish03.snd','player_music/sound/song06_nlrg_flourish04.snd','player_music/sound/song06_nlrg_flourish05.snd','player_music/sound/song06_nlrg_flourish06.snd','player_music/sound/song06_nlrg_flourish07.snd','player_music/sound/song06_nlrg_flourish08.snd','player_music/sound/song06_nlrg_intro.snd','player_music/sound/song06_nlrg_outro.snd'),
 ('ceremonial',2,'startMusic+ceremonial','slitherhorn',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',45,'player_music/sound/song09_shorn_main.snd','player_music/sound/song09_shorn_flourish01.snd','player_music/sound/song09_shorn_flourish02.snd','player_music/sound/song09_shorn_flourish03.snd','player_music/sound/song09_shorn_flourish04.snd','player_music/sound/song09_shorn_flourish05.snd','player_music/sound/song09_shorn_flourish06.snd','player_music/sound/song09_shorn_flourish07.snd','player_music/sound/song09_shorn_flourish08.snd','player_music/sound/song09_shorn_intro.snd','player_music/sound/song09_shorn_outro.snd'),
 ('ceremonial',6,'startMusic+ceremonial','fizz',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',45,'player_music/sound/song09_khorn_main.snd','player_music/sound/song09_khorn_flourish01.snd','player_music/sound/song09_khorn_flourish02.snd','player_music/sound/song09_khorn_flourish03.snd','player_music/sound/song09_khorn_flourish04.snd','player_music/sound/song09_khorn_flourish05.snd','player_music/sound/song09_khorn_flourish06.snd','player_music/sound/song09_khorn_flourish07.snd','player_music/sound/song09_khorn_flourish08.snd','player_music/sound/song09_khorn_intro.snd','player_music/sound/song09_khorn_outro.snd'),
 ('ceremonial',3,'startMusic+ceremonial','fanfar',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song09_shorn_main.snd','player_music/sound/song09_shorn_flourish01.snd','player_music/sound/song09_shorn_flourish02.snd','player_music/sound/song09_shorn_flourish03.snd','player_music/sound/song09_shorn_flourish04.snd','player_music/sound/song09_shorn_flourish05.snd','player_music/sound/song09_shorn_flourish06.snd','player_music/sound/song09_shorn_flourish07.snd','player_music/sound/song09_shorn_flourish08.snd','player_music/sound/song09_shorn_intro.snd','player_music/sound/song09_shorn_outro.snd'),
 ('ceremonial',5,'startMusic+ceremonial','kloohorn',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song09_khorn_main.snd','player_music/sound/song09_khorn_flourish01.snd','player_music/sound/song09_khorn_flourish02.snd','player_music/sound/song09_khorn_flourish03.snd','player_music/sound/song09_khorn_flourish04.snd','player_music/sound/song09_khorn_flourish05.snd','player_music/sound/song09_khorn_flourish06.snd','player_music/sound/song09_khorn_flourish07.snd','player_music/sound/song09_khorn_flourish08.snd','player_music/sound/song09_khorn_intro.snd','player_music/sound/song09_khorn_outro.snd'),
 ('ceremonial',10,'startMusic+ceremonial','mandoviol',' ',0,40,5,866729052,0,9,8,4,'healing_music_ability',55,'player_music/sound/song09_mand_main.snd','player_music/sound/song09_mand_flourish01.snd','player_music/sound/song09_mand_flourish02.snd','player_music/sound/song09_mand_flourish03.snd','player_music/sound/song09_mand_flourish04.snd','player_music/sound/song09_mand_flourish05.snd','player_music/sound/song09_mand_flourish06.snd','player_music/sound/song09_mand_flourish07.snd','player_music/sound/song09_mand_flourish08.snd','player_music/sound/song09_mand_intro.snd','player_music/sound/song09_mand_outro.snd'),
 ('ceremonial',1,'startMusic+ceremonial','traz',' ',0,40,5,866729052,0,9,10,5,'healing_music_ability',55,'player_music/sound/song09_shorn_main.snd','player_music/sound/song09_shorn_flourish01.snd','player_music/sound/song09_shorn_flourish02.snd','player_music/sound/song09_shorn_flourish03.snd','player_music/sound/song09_shorn_flourish04.snd','player_music/sound/song09_shorn_flourish05.snd','player_music/sound/song09_shorn_flourish06.snd','player_music/sound/song09_shorn_flourish07.snd','player_music/sound/song09_shorn_flourish08.snd','player_music/sound/song09_shorn_intro.snd','player_music/sound/song09_shorn_outro.snd'),
 ('ceremonial',7,'startMusic+ceremonial','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',55,'player_music/sound/song09_drum_main.snd','player_music/sound/song09_drum_flourish01.snd','player_music/sound/song09_drum_flourish02.snd','player_music/sound/song09_drum_flourish03.snd','player_music/sound/song09_drum_flourish04.snd','player_music/sound/song09_drum_flourish05.snd','player_music/sound/song09_drum_flourish06.snd','player_music/sound/song09_drum_flourish07.snd','player_music/sound/song09_drum_flourish08.snd','player_music/sound/song09_drum_intro.snd','player_music/sound/song09_drum_outro.snd'),
 ('ceremonial',4,'startMusic+ceremonial','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',50,'player_music/sound/song09_khorn_main.snd','player_music/sound/song09_khorn_flourish01.snd','player_music/sound/song09_khorn_flourish02.snd','player_music/sound/song09_khorn_flourish03.snd','player_music/sound/song09_khorn_flourish04.snd','player_music/sound/song09_khorn_flourish05.snd','player_music/sound/song09_khorn_flourish06.snd','player_music/sound/song09_khorn_flourish07.snd','player_music/sound/song09_khorn_flourish08.snd','player_music/sound/song09_khorn_intro.snd','player_music/sound/song09_khorn_outro.snd'),
 ('ceremonial',8,'startMusic+ceremonial','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',50,'player_music/sound/song09_drum_main.snd','player_music/sound/song09_drum_flourish01.snd','player_music/sound/song09_drum_flourish02.snd','player_music/sound/song09_drum_flourish03.snd','player_music/sound/song09_drum_flourish04.snd','player_music/sound/song09_drum_flourish05.snd','player_music/sound/song09_drum_flourish06.snd','player_music/sound/song09_drum_flourish07.snd','player_music/sound/song09_drum_flourish08.snd','player_music/sound/song09_drum_intro.snd','player_music/sound/song09_drum_outro.snd'),
 ('ceremonial',9,'startMusic+ceremonial','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',60,'player_music/sound/song09_nlrg_main.snd','player_music/sound/song09_nlrg_flourish01.snd','player_music/sound/song09_nlrg_flourish02.snd','player_music/sound/song09_nlrg_flourish03.snd','player_music/sound/song09_nlrg_flourish04.snd','player_music/sound/song09_nlrg_flourish05.snd','player_music/sound/song09_nlrg_flourish06.snd','player_music/sound/song09_nlrg_flourish07.snd','player_music/sound/song09_nlrg_flourish08.snd','player_music/sound/song09_nlrg_intro.snd','player_music/sound/song09_nlrg_outro.snd'),
 ('ballad',2,'startMusic+ballad','slitherhorn',' ',0,40,5,866729052,0,11,10,5,'healing_music_ability',60,'player_music/sound/song08_shorn_main.snd','player_music/sound/song08_shorn_flourish01.snd','player_music/sound/song08_shorn_flourish02.snd','player_music/sound/song08_shorn_flourish03.snd','player_music/sound/song08_shorn_flourish04.snd','player_music/sound/song08_shorn_flourish05.snd','player_music/sound/song08_shorn_flourish06.snd','player_music/sound/song08_shorn_flourish07.snd','player_music/sound/song08_shorn_flourish08.snd','player_music/sound/song08_shorn_intro.snd','player_music/sound/song08_shorn_outro.snd'),
 ('ballad',6,'startMusic+ballad','fizz',' ',0,40,5,866729052,0,11,10,5,'healing_music_ability',60,'player_music/sound/song08_khorn_main.snd','player_music/sound/song08_khorn_flourish01.snd','player_music/sound/song08_khorn_flourish02.snd','player_music/sound/song08_khorn_flourish03.snd','player_music/sound/song08_khorn_flourish04.snd','player_music/sound/song08_khorn_flourish05.snd','player_music/sound/song08_khorn_flourish06.snd','player_music/sound/song08_khorn_flourish07.snd','player_music/sound/song08_khorn_flourish08.snd','player_music/sound/song08_khorn_intro.snd','player_music/sound/song08_khorn_outro.snd'),
 ('ballad',3,'startMusic+ballad','fanfar',' ',0,40,5,866729052,0,11,10,5,'healing_music_ability',65,'player_music/sound/song08_shorn_main.snd','player_music/sound/song08_shorn_flourish01.snd','player_music/sound/song08_shorn_flourish02.snd','player_music/sound/song08_shorn_flourish03.snd','player_music/sound/song08_shorn_flourish04.snd','player_music/sound/song08_shorn_flourish05.snd','player_music/sound/song08_shorn_flourish06.snd','player_music/sound/song08_shorn_flourish07.snd','player_music/sound/song08_shorn_flourish08.snd','player_music/sound/song08_shorn_intro.snd','player_music/sound/song08_shorn_outro.snd'),
 ('ballad',5,'startMusic+ballad','kloohorn',' ',0,40,5,866729052,0,11,10,5,'healing_music_ability',65,'player_music/sound/song08_khorn_main.snd','player_music/sound/song08_khorn_flourish01.snd','player_music/sound/song08_khorn_flourish02.snd','player_music/sound/song08_khorn_flourish03.snd','player_music/sound/song08_khorn_flourish04.snd','player_music/sound/song08_khorn_flourish05.snd','player_music/sound/song08_khorn_flourish06.snd','player_music/sound/song08_khorn_flourish07.snd','player_music/sound/song08_khorn_flourish08.snd','player_music/sound/song08_khorn_intro.snd','player_music/sound/song08_khorn_outro.snd'),
 ('ballad',10,'startMusic+ballad','mandoviol',' ',0,40,5,866729052,0,11,10,5,'healing_music_ability',70,'player_music/sound/song08_mand_main.snd','player_music/sound/song08_mand_flourish01.snd','player_music/sound/song08_mand_flourish02.snd','player_music/sound/song08_mand_flourish03.snd','player_music/sound/song08_mand_flourish04.snd','player_music/sound/song08_mand_flourish05.snd','player_music/sound/song08_mand_flourish06.snd','player_music/sound/song08_mand_flourish07.snd','player_music/sound/song08_mand_flourish08.snd','player_music/sound/song08_mand_intro.snd','player_music/sound/song08_mand_outro.snd'),
 ('ballad',1,'startMusic+ballad','traz',' ',0,40,5,866729052,0,11,10,5,'healing_music_ability',70,'player_music/sound/song08_shorn_main.snd','player_music/sound/song08_shorn_flourish01.snd','player_music/sound/song08_shorn_flourish02.snd','player_music/sound/song08_shorn_flourish03.snd','player_music/sound/song08_shorn_flourish04.snd','player_music/sound/song08_shorn_flourish05.snd','player_music/sound/song08_shorn_flourish06.snd','player_music/sound/song08_shorn_flourish07.snd','player_music/sound/song08_shorn_flourish08.snd','player_music/sound/song08_shorn_intro.snd','player_music/sound/song08_shorn_outro.snd'),
 ('ballad',7,'startMusic+ballad','bandfill',' ',0,44,5,866729052,0,13,10,5,'healing_music_ability',70,'player_music/sound/song08_drum_main.snd','player_music/sound/song08_drum_flourish01.snd','player_music/sound/song08_drum_flourish02.snd','player_music/sound/song08_drum_flourish03.snd','player_music/sound/song08_drum_flourish04.snd','player_music/sound/song08_drum_flourish05.snd','player_music/sound/song08_drum_flourish06.snd','player_music/sound/song08_drum_flourish07.snd','player_music/sound/song08_drum_flourish08.snd','player_music/sound/song08_drum_intro.snd','player_music/sound/song08_drum_outro.snd'),
 ('ballad',4,'startMusic+ballad','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',65,'player_music/sound/song08_khorn_main.snd','player_music/sound/song08_khorn_flourish01.snd','player_music/sound/song08_khorn_flourish02.snd','player_music/sound/song08_khorn_flourish03.snd','player_music/sound/song08_khorn_flourish04.snd','player_music/sound/song08_khorn_flourish05.snd','player_music/sound/song08_khorn_flourish06.snd','player_music/sound/song08_khorn_flourish07.snd','player_music/sound/song08_khorn_flourish08.snd','player_music/sound/song08_khorn_intro.snd','player_music/sound/song08_khorn_outro.snd'),
 ('ballad',8,'startMusic+ballad','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',65,'player_music/sound/song08_drum_main.snd','player_music/sound/song08_drum_flourish01.snd','player_music/sound/song08_drum_flourish02.snd','player_music/sound/song08_drum_flourish03.snd','player_music/sound/song08_drum_flourish04.snd','player_music/sound/song08_drum_flourish05.snd','player_music/sound/song08_drum_flourish06.snd','player_music/sound/song08_drum_flourish07.snd','player_music/sound/song08_drum_flourish08.snd','player_music/sound/song08_drum_intro.snd','player_music/sound/song08_drum_outro.snd'),
 ('ballad',9,'startMusic+ballad','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',75,'player_music/sound/song08_nlrg_main.snd','player_music/sound/song08_nlrg_flourish01.snd','player_music/sound/song08_nlrg_flourish02.snd','player_music/sound/song08_nlrg_flourish03.snd','player_music/sound/song08_nlrg_flourish04.snd','player_music/sound/song08_nlrg_flourish05.snd','player_music/sound/song08_nlrg_flourish06.snd','player_music/sound/song08_nlrg_flourish07.snd','player_music/sound/song08_nlrg_flourish08.snd','player_music/sound/song08_nlrg_intro.snd','player_music/sound/song08_nlrg_outro.snd'),
 ('waltz',2,'startMusic+waltz','slitherhorn',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',70,'player_music/sound/song10_shorn_main.snd','player_music/sound/song10_shorn_flourish01.snd','player_music/sound/song10_shorn_flourish02.snd','player_music/sound/song10_shorn_flourish03.snd','player_music/sound/song10_shorn_flourish04.snd','player_music/sound/song10_shorn_flourish05.snd','player_music/sound/song10_shorn_flourish06.snd','player_music/sound/song10_shorn_flourish07.snd','player_music/sound/song10_shorn_flourish08.snd','player_music/sound/song10_shorn_intro.snd','player_music/sound/song10_shorn_outro.snd'),
 ('waltz',6,'startMusic+waltz','fizz',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',70,'player_music/sound/song10_khorn_main.snd','player_music/sound/song10_khorn_flourish01.snd','player_music/sound/song10_khorn_flourish02.snd','player_music/sound/song10_khorn_flourish03.snd','player_music/sound/song10_khorn_flourish04.snd','player_music/sound/song10_khorn_flourish05.snd','player_music/sound/song10_khorn_flourish06.snd','player_music/sound/song10_khorn_flourish07.snd','player_music/sound/song10_khorn_flourish08.snd','player_music/sound/song10_khorn_intro.snd','player_music/sound/song10_khorn_outro.snd'),
 ('waltz',3,'startMusic+waltz','fanfar',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',75,'player_music/sound/song10_shorn_main.snd','player_music/sound/song10_shorn_flourish01.snd','player_music/sound/song10_shorn_flourish02.snd','player_music/sound/song10_shorn_flourish03.snd','player_music/sound/song10_shorn_flourish04.snd','player_music/sound/song10_shorn_flourish05.snd','player_music/sound/song10_shorn_flourish06.snd','player_music/sound/song10_shorn_flourish07.snd','player_music/sound/song10_shorn_flourish08.snd','player_music/sound/song10_shorn_intro.snd','player_music/sound/song10_shorn_outro.snd'),
 ('waltz',5,'startMusic+waltz','kloohorn',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',75,'player_music/sound/song10_khorn_main.snd','player_music/sound/song10_khorn_flourish01.snd','player_music/sound/song10_khorn_flourish02.snd','player_music/sound/song10_khorn_flourish03.snd','player_music/sound/song10_khorn_flourish04.snd','player_music/sound/song10_khorn_flourish05.snd','player_music/sound/song10_khorn_flourish06.snd','player_music/sound/song10_khorn_flourish07.snd','player_music/sound/song10_khorn_flourish08.snd','player_music/sound/song10_khorn_intro.snd','player_music/sound/song10_khorn_outro.snd'),
 ('waltz',10,'startMusic+waltz','mandoviol',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',80,'player_music/sound/song10_mand_main.snd','player_music/sound/song10_mand_flourish01.snd','player_music/sound/song10_mand_flourish02.snd','player_music/sound/song10_mand_flourish03.snd','player_music/sound/song10_mand_flourish04.snd','player_music/sound/song10_mand_flourish05.snd','player_music/sound/song10_mand_flourish06.snd','player_music/sound/song10_mand_flourish07.snd','player_music/sound/song10_mand_flourish08.snd','player_music/sound/song10_mand_intro.snd','player_music/sound/song10_mand_outro.snd'),
 ('waltz',1,'startMusic+waltz','traz',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',80,'player_music/sound/song10_shorn_main.snd','player_music/sound/song10_shorn_flourish01.snd','player_music/sound/song10_shorn_flourish02.snd','player_music/sound/song10_shorn_flourish03.snd','player_music/sound/song10_shorn_flourish04.snd','player_music/sound/song10_shorn_flourish05.snd','player_music/sound/song10_shorn_flourish06.snd','player_music/sound/song10_shorn_flourish07.snd','player_music/sound/song10_shorn_flourish08.snd','player_music/sound/song10_shorn_intro.snd','player_music/sound/song10_shorn_outro.snd'),
 ('waltz',7,'startMusic+waltz','bandfill',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',80,'player_music/sound/song10_drum_main.snd','player_music/sound/song10_drum_flourish01.snd','player_music/sound/song10_drum_flourish02.snd','player_music/sound/song10_drum_flourish03.snd','player_music/sound/song10_drum_flourish04.snd','player_music/sound/song10_drum_flourish05.snd','player_music/sound/song10_drum_flourish06.snd','player_music/sound/song10_drum_flourish07.snd','player_music/sound/song10_drum_flourish08.snd','player_music/sound/song10_drum_intro.snd','player_music/sound/song10_drum_outro.snd'),
 ('waltz',4,'startMusic+waltz','flutedroopy',' ',0,44,5,866729052,0,15,12,6,'healing_music_ability',75,'player_music/sound/song10_khorn_main.snd','player_music/sound/song10_khorn_flourish01.snd','player_music/sound/song10_khorn_flourish02.snd','player_music/sound/song10_khorn_flourish03.snd','player_music/sound/song10_khorn_flourish04.snd','player_music/sound/song10_khorn_flourish05.snd','player_music/sound/song10_khorn_flourish06.snd','player_music/sound/song10_khorn_flourish07.snd','player_music/sound/song10_khorn_flourish08.snd','player_music/sound/song10_khorn_intro.snd','player_music/sound/song10_khorn_outro.snd'),
 ('waltz',8,'startMusic+waltz','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',75,'player_music/sound/song10_drum_main.snd','player_music/sound/song10_drum_flourish01.snd','player_music/sound/song10_drum_flourish02.snd','player_music/sound/song10_drum_flourish03.snd','player_music/sound/song10_drum_flourish04.snd','player_music/sound/song10_drum_flourish05.snd','player_music/sound/song10_drum_flourish06.snd','player_music/sound/song10_drum_flourish07.snd','player_music/sound/song10_drum_flourish08.snd','player_music/sound/song10_drum_intro.snd','player_music/sound/song10_drum_outro.snd'),
 ('waltz',9,'startMusic+waltz','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',85,'player_music/sound/song10_nlrg_main.snd','player_music/sound/song10_nlrg_flourish01.snd','player_music/sound/song10_nlrg_flourish02.snd','player_music/sound/song10_nlrg_flourish03.snd','player_music/sound/song10_nlrg_flourish04.snd','player_music/sound/song10_nlrg_flourish05.snd','player_music/sound/song10_nlrg_flourish06.snd','player_music/sound/song10_nlrg_flourish07.snd','player_music/sound/song10_nlrg_flourish08.snd','player_music/sound/song10_nlrg_intro.snd','player_music/sound/song10_nlrg_outro.snd'),
 ('jazz',2,'startMusic+jazz','slitherhorn',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',85,'player_music/sound/song02_shorn_main.snd','player_music/sound/song02_shorn_flourish01.snd','player_music/sound/song02_shorn_flourish02.snd','player_music/sound/song02_shorn_flourish03.snd','player_music/sound/song02_shorn_flourish04.snd','player_music/sound/song02_shorn_flourish05.snd','player_music/sound/song02_shorn_flourish06.snd','player_music/sound/song02_shorn_flourish07.snd','player_music/sound/song02_shorn_flourish08.snd','player_music/sound/song02_shorn_intro.snd','player_music/sound/song02_shorn_outro.snd'),
 ('jazz',6,'startMusic+jazz','fizz',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',85,'player_music/sound/song02_khorn_main.snd','player_music/sound/song02_khorn_flourish01.snd','player_music/sound/song02_khorn_flourish02.snd','player_music/sound/song02_khorn_flourish03.snd','player_music/sound/song02_khorn_flourish04.snd','player_music/sound/song02_khorn_flourish05.snd','player_music/sound/song02_khorn_flourish06.snd','player_music/sound/song02_khorn_flourish07.snd','player_music/sound/song02_khorn_flourish08.snd','player_music/sound/song02_khorn_intro.snd','player_music/sound/song02_khorn_outro.snd'),
 ('jazz',3,'startMusic+jazz','fanfar',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_shorn_main.snd','player_music/sound/song02_shorn_flourish01.snd','player_music/sound/song02_shorn_flourish02.snd','player_music/sound/song02_shorn_flourish03.snd','player_music/sound/song02_shorn_flourish04.snd','player_music/sound/song02_shorn_flourish05.snd','player_music/sound/song02_shorn_flourish06.snd','player_music/sound/song02_shorn_flourish07.snd','player_music/sound/song02_shorn_flourish08.snd','player_music/sound/song02_shorn_intro.snd','player_music/sound/song02_shorn_outro.snd'),
 ('jazz',5,'startMusic+jazz','kloohorn',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_khorn_main.snd','player_music/sound/song02_khorn_flourish01.snd','player_music/sound/song02_khorn_flourish02.snd','player_music/sound/song02_khorn_flourish03.snd','player_music/sound/song02_khorn_flourish04.snd','player_music/sound/song02_khorn_flourish05.snd','player_music/sound/song02_khorn_flourish06.snd','player_music/sound/song02_khorn_flourish07.snd','player_music/sound/song02_khorn_flourish08.snd','player_music/sound/song02_khorn_intro.snd','player_music/sound/song02_khorn_outro.snd'),
 ('jazz',10,'startMusic+jazz','mandoviol',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',95,'player_music/sound/song02_mand_main.snd','player_music/sound/song02_mand_flourish01.snd','player_music/sound/song02_mand_flourish02.snd','player_music/sound/song02_mand_flourish03.snd','player_music/sound/song02_mand_flourish04.snd','player_music/sound/song02_mand_flourish05.snd','player_music/sound/song02_mand_flourish06.snd','player_music/sound/song02_mand_flourish07.snd','player_music/sound/song02_mand_flourish08.snd','player_music/sound/song02_mand_intro.snd','player_music/sound/song02_mand_outro.snd'),
 ('jazz',1,'startMusic+jazz','traz',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',95,'player_music/sound/song02_shorn_main.snd','player_music/sound/song02_shorn_flourish01.snd','player_music/sound/song02_shorn_flourish02.snd','player_music/sound/song02_shorn_flourish03.snd','player_music/sound/song02_shorn_flourish04.snd','player_music/sound/song02_shorn_flourish05.snd','player_music/sound/song02_shorn_flourish06.snd','player_music/sound/song02_shorn_flourish07.snd','player_music/sound/song02_shorn_flourish08.snd','player_music/sound/song02_shorn_intro.snd','player_music/sound/song02_shorn_outro.snd'),
 ('jazz',7,'startMusic+jazz','bandfill',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',95,'player_music/sound/song02_drum_main.snd','player_music/sound/song02_drum_flourish01.snd','player_music/sound/song02_drum_flourish02.snd','player_music/sound/song02_drum_flourish03.snd','player_music/sound/song02_drum_flourish04.snd','player_music/sound/song02_drum_flourish05.snd','player_music/sound/song02_drum_flourish06.snd','player_music/sound/song02_drum_flourish07.snd','player_music/sound/song02_drum_flourish08.snd','player_music/sound/song02_drum_intro.snd','player_music/sound/song02_drum_outro.snd'),
 ('jazz',4,'startMusic+jazz','flutedroopy',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_khorn_main.snd','player_music/sound/song02_khorn_flourish01.snd','player_music/sound/song02_khorn_flourish02.snd','player_music/sound/song02_khorn_flourish03.snd','player_music/sound/song02_khorn_flourish04.snd','player_music/sound/song02_khorn_flourish05.snd','player_music/sound/song02_khorn_flourish06.snd','player_music/sound/song02_khorn_flourish07.snd','player_music/sound/song02_khorn_flourish08.snd','player_music/sound/song02_khorn_intro.snd','player_music/sound/song02_khorn_outro.snd'),
 ('jazz',8,'startMusic+jazz','omnibox',' ',0,48,5,866729052,0,17,12,6,'healing_music_ability',90,'player_music/sound/song02_drum_main.snd','player_music/sound/song02_drum_flourish01.snd','player_music/sound/song02_drum_flourish02.snd','player_music/sound/song02_drum_flourish03.snd','player_music/sound/song02_drum_flourish04.snd','player_music/sound/song02_drum_flourish05.snd','player_music/sound/song02_drum_flourish06.snd','player_music/sound/song02_drum_flourish07.snd','player_music/sound/song02_drum_flourish08.snd','player_music/sound/song02_drum_intro.snd','player_music/sound/song02_drum_outro.snd'),
 ('jazz',9,'startMusic+jazz','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song02_nlrg_main.snd','player_music/sound/song02_nlrg_flourish01.snd','player_music/sound/song02_nlrg_flourish02.snd','player_music/sound/song02_nlrg_flourish03.snd','player_music/sound/song02_nlrg_flourish04.snd','player_music/sound/song02_nlrg_flourish05.snd','player_music/sound/song02_nlrg_flourish06.snd','player_music/sound/song02_nlrg_flourish07.snd','player_music/sound/song02_nlrg_flourish08.snd','player_music/sound/song02_nlrg_intro.snd','player_music/sound/song02_nlrg_outro.snd'),
 ('virtuoso',2,'startMusic+virtuoso','slitherhorn',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_shorn_main.snd','player_music/sound/song03_shorn_flourish01.snd','player_music/sound/song03_shorn_flourish02.snd','player_music/sound/song03_shorn_flourish03.snd','player_music/sound/song03_shorn_flourish04.snd','player_music/sound/song03_shorn_flourish05.snd','player_music/sound/song03_shorn_flourish06.snd','player_music/sound/song03_shorn_flourish07.snd','player_music/sound/song03_shorn_flourish08.snd','player_music/sound/song03_shorn_intro.snd','player_music/sound/song03_shorn_outro.snd'),
 ('virtuoso',6,'startMusic+virtuoso','fizz',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_khorn_main.snd','player_music/sound/song03_khorn_flourish01.snd','player_music/sound/song03_khorn_flourish02.snd','player_music/sound/song03_khorn_flourish03.snd','player_music/sound/song03_khorn_flourish04.snd','player_music/sound/song03_khorn_flourish05.snd','player_music/sound/song03_khorn_flourish06.snd','player_music/sound/song03_khorn_flourish07.snd','player_music/sound/song03_khorn_flourish08.snd','player_music/sound/song03_khorn_intro.snd','player_music/sound/song03_khorn_outro.snd'),
 ('virtuoso',3,'startMusic+virtuoso','fanfar',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_shorn_main.snd','player_music/sound/song03_shorn_flourish01.snd','player_music/sound/song03_shorn_flourish02.snd','player_music/sound/song03_shorn_flourish03.snd','player_music/sound/song03_shorn_flourish04.snd','player_music/sound/song03_shorn_flourish05.snd','player_music/sound/song03_shorn_flourish06.snd','player_music/sound/song03_shorn_flourish07.snd','player_music/sound/song03_shorn_flourish08.snd','player_music/sound/song03_shorn_intro.snd','player_music/sound/song03_shorn_outro.snd'),
 ('virtuoso',5,'startMusic+virtuoso','kloohorn',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_khorn_main.snd','player_music/sound/song03_khorn_flourish01.snd','player_music/sound/song03_khorn_flourish02.snd','player_music/sound/song03_khorn_flourish03.snd','player_music/sound/song03_khorn_flourish04.snd','player_music/sound/song03_khorn_flourish05.snd','player_music/sound/song03_khorn_flourish06.snd','player_music/sound/song03_khorn_flourish07.snd','player_music/sound/song03_khorn_flourish08.snd','player_music/sound/song03_khorn_intro.snd','player_music/sound/song03_khorn_outro.snd'),
 ('virtuoso',10,'startMusic+virtuoso','mandoviol',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_mand_main.snd','player_music/sound/song03_mand_flourish01.snd','player_music/sound/song03_mand_flourish02.snd','player_music/sound/song03_mand_flourish03.snd','player_music/sound/song03_mand_flourish04.snd','player_music/sound/song03_mand_flourish05.snd','player_music/sound/song03_mand_flourish06.snd','player_music/sound/song03_mand_flourish07.snd','player_music/sound/song03_mand_flourish08.snd','player_music/sound/song03_mand_intro.snd','player_music/sound/song03_mand_outro.snd'),
 ('virtuoso',1,'startMusic+virtuoso','traz',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_shorn_main.snd','player_music/sound/song03_shorn_flourish01.snd','player_music/sound/song03_shorn_flourish02.snd','player_music/sound/song03_shorn_flourish03.snd','player_music/sound/song03_shorn_flourish04.snd','player_music/sound/song03_shorn_flourish05.snd','player_music/sound/song03_shorn_flourish06.snd','player_music/sound/song03_shorn_flourish07.snd','player_music/sound/song03_shorn_flourish08.snd','player_music/sound/song03_shorn_intro.snd','player_music/sound/song03_shorn_outro.snd'),
 ('virtuoso',7,'startMusic+virtuoso','bandfill',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_drum_main.snd','player_music/sound/song03_drum_flourish01.snd','player_music/sound/song03_drum_flourish02.snd','player_music/sound/song03_drum_flourish03.snd','player_music/sound/song03_drum_flourish04.snd','player_music/sound/song03_drum_flourish05.snd','player_music/sound/song03_drum_flourish06.snd','player_music/sound/song03_drum_flourish07.snd','player_music/sound/song03_drum_flourish08.snd','player_music/sound/song03_drum_intro.snd','player_music/sound/song03_drum_outro.snd'),
 ('virtuoso',4,'startMusic+virtuoso','flutedroopy',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_khorn_main.snd','player_music/sound/song03_khorn_flourish01.snd','player_music/sound/song03_khorn_flourish02.snd','player_music/sound/song03_khorn_flourish03.snd','player_music/sound/song03_khorn_flourish04.snd','player_music/sound/song03_khorn_flourish05.snd','player_music/sound/song03_khorn_flourish06.snd','player_music/sound/song03_khorn_flourish07.snd','player_music/sound/song03_khorn_flourish08.snd','player_music/sound/song03_khorn_intro.snd','player_music/sound/song03_khorn_outro.snd'),
 ('virtuoso',8,'startMusic+virtuoso','omnibox',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_drum_main.snd','player_music/sound/song03_drum_flourish01.snd','player_music/sound/song03_drum_flourish02.snd','player_music/sound/song03_drum_flourish03.snd','player_music/sound/song03_drum_flourish04.snd','player_music/sound/song03_drum_flourish05.snd','player_music/sound/song03_drum_flourish06.snd','player_music/sound/song03_drum_flourish07.snd','player_music/sound/song03_drum_flourish08.snd','player_music/sound/song03_drum_intro.snd','player_music/sound/song03_drum_outro.snd'),
 ('virtuoso',9,'startMusic+virtuoso','nalargon',' ',0,48,5,866729052,0,20,14,7,'healing_music_ability',100,'player_music/sound/song03_nlrg_main.snd','player_music/sound/song03_nlrg_flourish01.snd','player_music/sound/song03_nlrg_flourish02.snd','player_music/sound/song03_nlrg_flourish03.snd','player_music/sound/song03_nlrg_flourish04.snd','player_music/sound/song03_nlrg_flourish05.snd','player_music/sound/song03_nlrg_flourish06.snd','player_music/sound/song03_nlrg_flourish07.snd','player_music/sound/song03_nlrg_flourish08.snd','player_music/sound/song03_nlrg_intro.snd','player_music/sound/song03_nlrg_outro.snd'),
 ('western',2,'startMusic+western','slitherhorn',' ',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song16_shorn_main.snd','player_music/sound/song16_shorn_flourish01.snd','player_music/sound/song16_shorn_flourish02.snd','player_music/sound/song16_shorn_flourish03.snd','player_music/sound/song16_shorn_flourish04.snd','player_music/sound/song16_shorn_flourish05.snd','player_music/sound/song16_shorn_flourish06.snd','player_music/sound/song16_shorn_flourish07.snd','player_music/sound/song16_shorn_flourish08.snd','player_music/sound/song16_shorn_intro.snd','player_music/sound/song16_shorn_outro.snd'),
 ('western',6,'startMusic+western','fizz',' ',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',40,'player_music/sound/song16_khorn_main.snd','player_music/sound/song16_khorn_flourish01.snd','player_music/sound/song16_khorn_flourish02.snd','player_music/sound/song16_khorn_flourish03.snd','player_music/sound/song16_khorn_flourish04.snd','player_music/sound/song16_khorn_flourish05.snd','player_music/sound/song16_khorn_flourish06.snd','player_music/sound/song16_khorn_flourish07.snd','player_music/sound/song16_khorn_flourish08.snd','player_music/sound/song16_khorn_intro.snd','player_music/sound/song16_khorn_outro.snd'),
 ('western',3,'startMusic+western','fanfar',' ',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song16_shorn_main.snd','player_music/sound/song16_shorn_flourish01.snd','player_music/sound/song16_shorn_flourish02.snd','player_music/sound/song16_shorn_flourish03.snd','player_music/sound/song16_shorn_flourish04.snd','player_music/sound/song16_shorn_flourish05.snd','player_music/sound/song16_shorn_flourish06.snd','player_music/sound/song16_shorn_flourish07.snd','player_music/sound/song16_shorn_flourish08.snd','player_music/sound/song16_shorn_intro.snd','player_music/sound/song16_shorn_outro.snd'),
 ('western',5,'startMusic+western','kloohorn',' ',0,36,6.43,866729052,0,7,8,4,'healing_music_ability',45,'player_music/sound/song16_khorn_main.snd','player_music/sound/song16_khorn_flourish01.snd','player_music/sound/song16_khorn_flourish02.snd','player_music/sound/song16_khorn_flourish03.snd','player_music/sound/song16_khorn_flourish04.snd','player_music/sound/song16_khorn_flourish05.snd','player_music/sound/song16_khorn_flourish06.snd','player_music/sound/song16_khorn_flourish07.snd','player_music/sound/song16_khorn_flourish08.snd','player_music/sound/song16_khorn_intro.snd','player_music/sound/song16_khorn_outro.snd');
INSERT INTO `swgemu`.`performance_performance` VALUES  ('western',10,'startMusic+western','mandoviol',' ',0,40,6.43,866729052,0,9,8,4,'healing_music_ability',50,'player_music/sound/song16_mand_main.snd','player_music/sound/song16_mand_flourish01.snd','player_music/sound/song16_mand_flourish02.snd','player_music/sound/song16_mand_flourish03.snd','player_music/sound/song16_mand_flourish04.snd','player_music/sound/song16_mand_flourish05.snd','player_music/sound/song16_mand_flourish06.snd','player_music/sound/song16_mand_flourish07.snd','player_music/sound/song16_mand_flourish08.snd','player_music/sound/song16_mand_intro.snd','player_music/sound/song16_mand_outro.snd'),
 ('western',1,'startMusic+western','traz',' ',0,40,6.43,866729052,0,9,10,5,'healing_music_ability',50,'player_music/sound/song16_shorn_main.snd','player_music/sound/song16_shorn_flourish01.snd','player_music/sound/song16_shorn_flourish02.snd','player_music/sound/song16_shorn_flourish03.snd','player_music/sound/song16_shorn_flourish04.snd','player_music/sound/song16_shorn_flourish05.snd','player_music/sound/song16_shorn_flourish06.snd','player_music/sound/song16_shorn_flourish07.snd','player_music/sound/song16_shorn_flourish08.snd','player_music/sound/song16_shorn_intro.snd','player_music/sound/song16_shorn_outro.snd'),
 ('western',7,'startMusic+western','bandfill',' ',0,44,6.43,866729052,0,13,10,5,'healing_music_ability',50,'player_music/sound/song16_drum_main.snd','player_music/sound/song16_drum_flourish01.snd','player_music/sound/song16_drum_flourish02.snd','player_music/sound/song16_drum_flourish03.snd','player_music/sound/song16_drum_flourish04.snd','player_music/sound/song16_drum_flourish05.snd','player_music/sound/song16_drum_flourish06.snd','player_music/sound/song16_drum_flourish07.snd','player_music/sound/song16_drum_flourish08.snd','player_music/sound/song16_drum_intro.snd','player_music/sound/song16_drum_outro.snd'),
 ('western',4,'startMusic+western','flutedroopy',' ',0,44,6.43,866729052,0,15,12,6,'healing_music_ability',45,'player_music/sound/song16_khorn_main.snd','player_music/sound/song16_khorn_flourish01.snd','player_music/sound/song16_khorn_flourish02.snd','player_music/sound/song16_khorn_flourish03.snd','player_music/sound/song16_khorn_flourish04.snd','player_music/sound/song16_khorn_flourish05.snd','player_music/sound/song16_khorn_flourish06.snd','player_music/sound/song16_khorn_flourish07.snd','player_music/sound/song16_khorn_flourish08.snd','player_music/sound/song16_khorn_intro.snd','player_music/sound/song16_khorn_outro.snd'),
 ('western',8,'startMusic+western','omnibox',' ',0,48,6.43,866729052,0,17,12,6,'healing_music_ability',45,'player_music/sound/song16_drum_main.snd','player_music/sound/song16_drum_flourish01.snd','player_music/sound/song16_drum_flourish02.snd','player_music/sound/song16_drum_flourish03.snd','player_music/sound/song16_drum_flourish04.snd','player_music/sound/song16_drum_flourish05.snd','player_music/sound/song16_drum_flourish06.snd','player_music/sound/song16_drum_flourish07.snd','player_music/sound/song16_drum_flourish08.snd','player_music/sound/song16_drum_intro.snd','player_music/sound/song16_drum_outro.snd'),
 ('western',9,'startMusic+western','nalargon',' ',0,48,6.43,866729052,0,20,14,7,'healing_music_ability',55,'player_music/sound/song16_nlrg_main.snd','player_music/sound/song16_nlrg_flourish01.snd','player_music/sound/song16_nlrg_flourish02.snd','player_music/sound/song16_nlrg_flourish03.snd','player_music/sound/song16_nlrg_flourish04.snd','player_music/sound/song16_nlrg_flourish05.snd','player_music/sound/song16_nlrg_flourish06.snd','player_music/sound/song16_nlrg_flourish07.snd','player_music/sound/song16_nlrg_flourish08.snd','player_music/sound/song16_nlrg_intro.snd','player_music/sound/song16_nlrg_outro.snd'),
 ('basic',0,' ',' ','startDance+basic',1,28,10,-1788534963,0,4,4,2,'healing_dance_ability',5,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('rhythmic',0,' ',' ','startDance+rhythmic',3,28,10,-1788534963,0,4,4,2,'healing_dance_ability',5,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('basic2',0,' ',' ','startDance+basic2',2,32,10,-1788534963,0,6,6,3,'healing_dance_ability',10,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('rhythmic2',0,' ',' ','startDance+rhythmic2',4,32,10,-1788534963,0,8,6,3,'healing_dance_ability',15,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('footloose',0,' ',' ','startDance+footloose',15,36,10,-1788534963,0,12,6,3,'healing_dance_ability',20,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('formal',0,' ',' ','startDance+formal',17,36,10,-1788534963,0,14,8,4,'healing_dance_ability',30,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('footloose2',0,' ',' ','startDance+footloose2',16,40,10,-1788534963,0,18,8,4,'healing_dance_ability',40,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('formal2',0,' ',' ','startDance+formal2',18,40,10,-1788534963,0,18,8,4,'healing_dance_ability',40,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('popular',0,' ',' ','startDance+popular',9,40,10,-1788534963,0,18,10,5,'healing_dance_ability',50,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('poplock',0,' ',' ','startDance+poplock',13,40,10,-1788534963,0,18,10,5,'healing_dance_ability',50,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('popular2',0,' ',' ','startDance+popular2',10,40,10,-1788534963,0,22,10,5,'healing_dance_ability',60,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('poplock2',0,' ',' ','startDance+poplock2',14,44,10,-1788534963,0,26,10,5,'healing_dance_ability',70,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('lyrical',0,' ',' ','startDance+lyrical',11,44,10,-1788534963,0,30,10,6,'healing_dance_ability',80,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('exotic',0,' ',' ','startDance+exotic',5,48,10,-1788534963,0,34,10,6,'healing_dance_ability',90,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('exotic2',0,' ',' ','startDance+exotic2',6,48,10,-1788534963,0,34,12,6,'healing_dance_ability',90,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('lyrical2',0,' ',' ','startDance+lyrical2',12,48,10,-1788534963,0,40,12,7,'healing_dance_ability',100,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('exotic3',0,' ',' ','startDance+exotic3',7,48,10,-1788534963,0,40,12,7,'healing_dance_ability',100,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('exotic4',0,' ',' ','startDance+exotic4',8,48,10,-1788534963,0,40,14,7,'healing_dance_ability',100,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('theatrical',0,' ',' ','startDance+theatrical',21,36,10.25,-1788534963,0,12,6,3,'healing_dance_ability',50,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' '),
 ('theatrical2',0,' ',' ','startDance+theatrical2',22,40,13.1,-1788534963,0,18,8,4,'healing_dance_ability',70,' ',' ',' ',' ',' ',' ',' ',' ',' ',' ',' ');
UNLOCK TABLES;
/*!40000 ALTER TABLE `performance_performance` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`sessions`
--

DROP TABLE IF EXISTS `swgemu`.`sessions`;
CREATE TABLE  `swgemu`.`sessions` (
  `account_id` int(10) unsigned NOT NULL DEFAULT '0',
  `session_id` int(10) unsigned NOT NULL,
  `ip` varchar(15) NOT NULL,
  `expires` datetime NOT NULL,
  PRIMARY KEY (`account_id`) USING BTREE
) ENGINE=MyISAM DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`sessions`
--

/*!40000 ALTER TABLE `sessions` DISABLE KEYS */;
LOCK TABLES `sessions` WRITE;
UNLOCK TABLES;
/*!40000 ALTER TABLE `sessions` ENABLE KEYS */;


--
-- Definition of table `swgemu`.`skills`
--

DROP TABLE IF EXISTS `swgemu`.`skills`;
CREATE TABLE  `swgemu`.`skills` (
  `skill_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `skill_name` varchar(52) DEFAULT NULL,
  `skill_parent` varchar(52) DEFAULT NULL,
  `skill_graph_type` varchar(10) DEFAULT NULL,
  `skill_god_only` tinyint(1) DEFAULT NULL,
  `skill_is_title` tinyint(1) DEFAULT NULL,
  `skill_is_profession` tinyint(1) DEFAULT NULL,
  `skill_is_hidden` tinyint(1) DEFAULT NULL,
  `skill_money_required` int(10) unsigned DEFAULT NULL,
  `skill_points_required` int(10) unsigned DEFAULT NULL,
  `skill_requirements_count` int(10) unsigned DEFAULT NULL,
  `skill_requirements` varchar(201) DEFAULT NULL,
  `skill_preclusions` varchar(50) DEFAULT NULL,
  `skill_xp_type` varchar(40) DEFAULT NULL,
  `skill_xp_cost` int(10) unsigned DEFAULT NULL,
  `skill_xp_cap` int(10) unsigned DEFAULT NULL,
  `skill_required_missions` varchar(1) DEFAULT NULL,
  `skill_apprenticeships_required` int(10) unsigned DEFAULT NULL,
  `skill_stats_required` varchar(1) DEFAULT NULL,
  `skill_species_required` varchar(56) DEFAULT NULL,
  `skill_jedi_state_required` varchar(16) DEFAULT NULL,
  `skill_abilities` varchar(1) DEFAULT NULL,
  `skill_commands` text,
  `skill_mods` text,
  `skill_schematics_granted` varchar(123) DEFAULT NULL,
  `skill_schematics_revoked` varchar(1) DEFAULT NULL,
  `skill_is_searchable` tinyint(1) DEFAULT NULL,
  `skill_ender` int(10) unsigned DEFAULT NULL,
  PRIMARY KEY (`skill_id`),
  UNIQUE KEY `skill_id` (`skill_id`)
) ENGINE=MyISAM AUTO_INCREMENT=1069 DEFAULT CHARSET=latin1;

--
-- Dumping data for table `swgemu`.`skills`
--

/*!40000 ALTER TABLE `skills` DISABLE KEYS */;
LOCK TABLES `skills` WRITE;
INSERT INTO `swgemu`.`skills` VALUES  (1,'combat_melee_basic',' ','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (2,'combat_ranged_weapons_basic',' ','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (3,'demo_combat',' ','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (4,'common_knowledge',' ','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (5,'utility',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (6,'utility_beta','utility','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (7,'utility_beta_demo_combat','utility_beta','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (8,'utility_player','utility','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (9,'social',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (10,'social_entertainer','social','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (11,'social_entertainer_novice','social_entertainer','fourByFour',0,1,0,0,100,15,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','private_entertainer_novice,musician,dancer,imagedesigner,startDance,stopDance,startMusic,stopMusic,flourish+1,flourish+2,flourish+3,flourish+4,flourish+5,flourish+6,flourish+7,flourish+8,startDance+basic,startDance+rhythmic,startMusic+starwars1,slitherhorn,bandflourish','healing_dance_wound=5,healing_music_wound=5,healing_music_ability=5,healing_dance_ability=5,hair=1,face=1','craftInstrumentGroupA',' ',1,0),
 (12,'social_entertainer_master','social_entertainer','fourByFour',0,1,0,0,5000,6,0,'social_entertainer_hairstyle_04,social_entertainer_music_04,social_entertainer_dance_04,social_entertainer_healing_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_entertainer_master,startDance+footloose2,startDance+formal2,startMusic+ceremonial,mandoviol','healing_dance_ability=10,healing_music_ability=10,healing_dance_wound=10,healing_music_wound=10',' ',' ',1,0),
 (13,'social_entertainer_hairstyle_01','social_entertainer','fourByFour',0,0,0,0,1000,2,0,'social_entertainer_novice',' ','imagedesigner',1000,10000,' ',0,' ',' ','none',' ','private_entertainer_hair_1','hair=1',' ',' ',1,0),
 (14,'social_entertainer_hairstyle_02','social_entertainer_hairstyle_01','fourByFour',0,0,0,0,2000,3,0,'social_entertainer_hairstyle_01',' ','imagedesigner',5000,20000,' ',0,' ',' ','none',' ','private_entertainer_hair_2','markings=1,face=1',' ',' ',1,0),
 (15,'social_entertainer_hairstyle_03','social_entertainer_hairstyle_02','fourByFour',0,0,0,0,3000,4,0,'social_entertainer_hairstyle_02',' ','imagedesigner',10000,30000,' ',0,' ',' ','none',' ','private_entertainer_hair_3','hair=1',' ',' ',1,0),
 (16,'social_entertainer_hairstyle_04','social_entertainer_hairstyle_03','fourByFour',0,1,0,0,4000,5,0,'social_entertainer_hairstyle_03',' ','imagedesigner',15000,30000,' ',0,' ',' ','none',' ','private_entertainer_hair_4','hair=1,face=1',' ',' ',1,0),
 (17,'social_entertainer_music_01','social_entertainer','fourByFour',0,0,0,0,1000,2,0,'social_entertainer_novice',' ','music',1000,10000,' ',0,' ',' ','none',' ','private_entertainer_music_1,startMusic+rock,fizz','healing_music_ability=5',' ',' ',1,0),
 (18,'social_entertainer_music_02','social_entertainer_music_01','fourByFour',0,0,0,0,2000,3,0,'social_entertainer_music_01',' ','music',5000,30000,' ',0,' ',' ','none',' ','private_entertainer_music_2,startMusic+starwars2','healing_music_ability=5','craftInstrumentGroupB',' ',1,0),
 (19,'social_entertainer_music_03','social_entertainer_music_02','fourByFour',0,0,0,0,3000,4,0,'social_entertainer_music_02',' ','music',15000,90000,' ',0,' ',' ','none',' ','private_entertainer_music_3,startMusic+folk,fanfar','healing_music_ability=5',' ',' ',1,0),
 (20,'social_entertainer_music_04','social_entertainer_music_03','fourByFour',0,1,0,0,4000,5,0,'social_entertainer_music_03',' ','music',45000,150000,' ',0,' ',' ','none',' ','private_entertainer_music_4,startMusic+starwars3,kloohorn','healing_music_ability=10',' ',' ',1,0),
 (21,'social_entertainer_dance_01','social_entertainer','fourByFour',0,0,0,0,1000,2,0,'social_entertainer_novice',' ','dance',1000,10000,' ',0,' ',' ','none',' ','private_entertainer_dance_1,startDance+basic2','healing_dance_ability=5',' ',' ',1,0),
 (22,'social_entertainer_dance_02','social_entertainer_dance_01','fourByFour',0,0,0,0,2000,3,0,'social_entertainer_dance_01',' ','dance',5000,30000,' ',0,' ',' ','none',' ','private_entertainer_dance_2,startDance+rhythmic2','healing_dance_ability=5',' ',' ',1,0),
 (23,'social_entertainer_dance_03','social_entertainer_dance_02','fourByFour',0,0,0,0,3000,4,0,'social_entertainer_dance_02',' ','dance',15000,90000,' ',0,' ',' ','none',' ','private_entertainer_dance_3,startDance+footloose','healing_dance_ability=5',' ',' ',1,0),
 (24,'social_entertainer_dance_04','social_entertainer_dance_03','fourByFour',0,1,0,0,4000,5,0,'social_entertainer_dance_03',' ','dance',45000,150000,' ',0,' ',' ','none',' ','private_entertainer_dance_4,startDance+formal','healing_dance_ability=10',' ',' ',1,0),
 (25,'social_entertainer_healing_01','social_entertainer','fourByFour',0,0,0,0,1000,2,0,'social_entertainer_novice',' ','entertainer_healing',1000,10000,' ',0,' ',' ','none',' ','private_entertainer_healing_1','healing_dance_wound=5,healing_music_wound=5',' ',' ',1,0),
 (26,'social_entertainer_healing_02','social_entertainer_healing_01','fourByFour',0,0,0,0,2000,3,0,'social_entertainer_healing_01',' ','entertainer_healing',5000,20000,' ',0,' ',' ','none',' ','private_entertainer_healing_2','healing_dance_wound=5,healing_music_wound=5',' ',' ',1,0),
 (27,'social_entertainer_healing_03','social_entertainer_healing_02','fourByFour',0,0,0,0,3000,4,0,'social_entertainer_healing_02',' ','entertainer_healing',10000,50000,' ',0,' ',' ','none',' ','private_entertainer_healing_3','healing_dance_wound=5,healing_music_wound=5',' ',' ',1,0),
 (28,'social_entertainer_healing_04','social_entertainer_healing_03','fourByFour',0,1,0,0,4000,5,0,'social_entertainer_healing_03',' ','entertainer_healing',25000,75000,' ',0,' ',' ','none',' ','private_entertainer_healing_4','healing_dance_wound=5,healing_music_wound=5',' ',' ',1,0),
 (29,'outdoors',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (30,'outdoors_scout','outdoors','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (31,'outdoors_scout_novice','outdoors_scout','fourByFour',0,1,0,0,100,15,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','private_scout_novice,harvestCorpse,throwWiredMeshTrap,throwLecepaninDart','trapping=5,camp=5,creature_knowledge=5,creature_harvesting=15','craftScoutCampGroupA,craftScoutTrapGroupNovice',' ',1,0),
 (32,'outdoors_scout_master','outdoors_scout','fourByFour',0,1,0,0,5000,6,0,'outdoors_scout_movement_04,outdoors_scout_tools_04,outdoors_scout_harvest_04,outdoors_scout_camp_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_scout_master','slope_move=10,burst_run=10,camp=10,foraging=15,creature_knowledge=10,creature_harvesting=5,mask_scent=30,trapping=20',' ',' ',1,0),
 (33,'outdoors_scout_movement_01','outdoors_scout','fourByFour',0,0,0,0,1000,2,0,'outdoors_scout_novice',' ','scout',1000,10000,' ',0,' ',' ','none',' ','private_scout_movement_1','slope_move=20',' ',' ',1,0),
 (34,'outdoors_scout_movement_02','outdoors_scout_movement_01','fourByFour',0,0,0,0,2000,3,0,'outdoors_scout_movement_01',' ','scout',5000,20000,' ',0,' ',' ','none',' ','private_scout_movement_2,maskscent','burst_run=20,mask_scent=20',' ',' ',1,0),
 (35,'outdoors_scout_movement_03','outdoors_scout_movement_02','fourByFour',0,0,0,0,3000,4,0,'outdoors_scout_movement_02',' ','scout',10000,30000,' ',0,' ',' ','none',' ','private_scout_movement_3','slope_move=20,mask_scent=20',' ',' ',1,0),
 (36,'outdoors_scout_movement_04','outdoors_scout_movement_03','fourByFour',0,1,0,0,4000,5,0,'outdoors_scout_movement_03',' ','scout',15000,30000,' ',0,' ',' ','none',' ','private_scout_movement_4','burst_run=20,mask_scent=30',' ',' ',1,0),
 (37,'outdoors_scout_tools_01','outdoors_scout','fourByFour',0,0,0,0,1000,2,0,'outdoors_scout_novice',' ','trapping',1000,10000,' ',0,' ',' ','none',' ','private_scout_tools_1,throwGlowJuiceTrap,throwSharpBoneSpur','trapping=5','craftScoutTrapGroupA',' ',1,0),
 (38,'outdoors_scout_tools_02','outdoors_scout_tools_01','fourByFour',0,0,0,0,2000,3,0,'outdoors_scout_tools_01',' ','trapping',5000,20000,' ',0,' ',' ','none',' ','private_scout_tools_2,throwNoiseMaker,throwStinkBomb','trapping=5','craftScoutTrapGroupB',' ',1,0),
 (39,'outdoors_scout_tools_03','outdoors_scout_tools_02','fourByFour',0,0,0,0,3000,4,0,'outdoors_scout_tools_02',' ','trapping',10000,30000,' ',0,' ',' ','none',' ','private_scout_tools_3,throwGlowWireTrap,throwPhecnacineDart','trapping=5','craftScoutTrapGroupC',' ',1,0),
 (40,'outdoors_scout_tools_04','outdoors_scout_tools_03','fourByFour',0,1,0,0,4000,5,0,'outdoors_scout_tools_03',' ','trapping',15000,30000,' ',0,' ',' ','none',' ','private_scout_tools_4,throwAdhesiveMesh','trapping=10','craftScoutTrapGroupD',' ',1,0),
 (41,'outdoors_scout_harvest_01','outdoors_scout','fourByFour',0,0,0,0,1000,2,0,'outdoors_scout_novice',' ','scout',1000,10000,' ',0,' ',' ','none',' ','private_scout_harvest_1','creature_knowledge=5,creature_harvesting=5',' ',' ',1,0),
 (42,'outdoors_scout_harvest_02','outdoors_scout_harvest_01','fourByFour',0,0,0,0,2000,3,0,'outdoors_scout_harvest_01',' ','scout',5000,20000,' ',0,' ',' ','none',' ','private_scout_harvest_2','creature_knowledge=10,creature_harvesting=10,creature_hit_bonus=10',' ',' ',1,0),
 (43,'outdoors_scout_harvest_03','outdoors_scout_harvest_02','fourByFour',0,0,0,0,3000,4,0,'outdoors_scout_harvest_02',' ','scout',10000,30000,' ',0,' ',' ','none',' ','private_scout_harvest_3','creature_knowledge=10,creature_harvesting=5',' ',' ',1,0),
 (44,'outdoors_scout_harvest_04','outdoors_scout_harvest_03','fourByFour',0,1,0,0,4000,5,0,'outdoors_scout_harvest_03',' ','scout',15000,30000,' ',0,' ',' ','none',' ','private_scout_harvest_4','creature_knowledge=10,creature_harvesting=10',' ',' ',1,0),
 (45,'outdoors_scout_camp_01','outdoors_scout','fourByFour',0,0,0,0,1000,2,0,'outdoors_scout_novice',' ','camp',1000,10000,' ',0,' ',' ','none',' ','private_scout_camp_1,forage','camp=5,foraging=5',' ',' ',1,0),
 (46,'outdoors_scout_camp_02','outdoors_scout_camp_01','fourByFour',0,0,0,0,2000,3,0,'outdoors_scout_camp_01',' ','camp',5000,20000,' ',0,' ',' ','none',' ','private_scout_camp_2','camp=10,foraging=10','craftScoutCampGroupB',' ',1,0),
 (47,'outdoors_scout_camp_03','outdoors_scout_camp_02','fourByFour',0,0,0,0,3000,4,0,'outdoors_scout_camp_02',' ','camp',10000,40000,' ',0,' ',' ','none',' ','private_scout_camp_3','camp=10,foraging=10',' ',' ',1,0),
 (48,'outdoors_scout_camp_04','outdoors_scout_camp_03','fourByFour',0,1,0,0,4000,5,0,'outdoors_scout_camp_03',' ','camp',20000,40000,' ',0,' ',' ','none',' ','private_scout_camp_4','camp=10,foraging=10','craftScoutCampGroupC',' ',1,0),
 (49,'science',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (50,'science_medic','science','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (51,'science_medic_novice','science_medic','fourByFour',0,1,0,0,100,15,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','private_medic_novice,healDamage,healWound,medicalForage,tendWound,tendDamage,diagnose','healing_injury_treatment=5,healing_wound_treatment=5,healing_ability=5,healing_injury_speed=5,medicine_assembly=10,medicine_experimentation=10,medical_foraging=10','craftMedicineComponentGroupA,craftMedicineStimpackGroupA',' ',1,0),
 (52,'science_medic_master','science_medic','fourByFour',0,1,0,0,5000,6,0,'science_medic_injury_04,science_medic_injury_speed_04,science_medic_ability_04,science_medic_crafting_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_medic_master','healing_injury_treatment=25,healing_ability=10,medical_foraging=25','craftMedicineStimpackGroupD',' ',1,0),
 (53,'science_medic_injury_01','science_medic','fourByFour',0,0,0,0,1000,2,0,'science_medic_novice',' ','medical',1000,10000,' ',0,' ',' ','none',' ','private_medic_injury_1','healing_injury_treatment=15',' ',' ',1,0),
 (54,'science_medic_injury_02','science_medic_injury_01','fourByFour',0,0,0,0,2000,3,0,'science_medic_injury_01',' ','medical',5000,20000,' ',0,' ',' ','none',' ','private_medic_injury_2,firstAid','healing_injury_treatment=15',' ',' ',1,0),
 (55,'science_medic_injury_03','science_medic_injury_02','fourByFour',0,0,0,0,3000,4,0,'science_medic_injury_02',' ','medical',10000,30000,' ',0,' ',' ','none',' ','private_medic_injury_3','healing_injury_treatment=15',' ',' ',1,0),
 (56,'science_medic_injury_04','science_medic_injury_03','fourByFour',0,1,0,0,4000,5,0,'science_medic_injury_03',' ','medical',15000,30000,' ',0,' ',' ','none',' ','private_medic_injury_4,quickHeal','healing_injury_treatment=25',' ',' ',1,0),
 (57,'science_medic_injury_speed_01','science_medic','fourByFour',0,0,0,0,1000,2,0,'science_medic_novice',' ','medical',1000,10000,' ',0,' ',' ','none',' ','private_medic_speed_1','healing_injury_speed=15',' ',' ',1,0),
 (58,'science_medic_injury_speed_02','science_medic_injury_speed_01','fourByFour',0,0,0,0,2000,3,0,'science_medic_injury_speed_01',' ','medical',5000,20000,' ',0,' ',' ','none',' ','private_medic_speed_2,dragIncapacitatedPlayer','healing_injury_speed=15',' ',' ',1,0),
 (59,'science_medic_injury_speed_03','science_medic_injury_speed_02','fourByFour',0,0,0,0,3000,4,0,'science_medic_injury_speed_02',' ','medical',10000,30000,' ',0,' ',' ','none',' ','private_medic_speed_3','healing_injury_speed=15',' ',' ',1,0),
 (60,'science_medic_injury_speed_04','science_medic_injury_speed_03','fourByFour',0,1,0,0,4000,5,0,'science_medic_injury_speed_03',' ','medical',15000,30000,' ',0,' ',' ','none',' ','private_medic_speed_4','healing_injury_speed=25',' ',' ',1,0),
 (61,'science_medic_ability_01','science_medic','fourByFour',0,0,0,0,1000,2,0,'science_medic_novice',' ','medical',1000,10000,' ',0,' ',' ','none',' ','private_medic_ability_1','healing_ability=5,medical_foraging=15',' ',' ',1,0),
 (62,'science_medic_ability_02','science_medic_ability_01','fourByFour',0,0,0,0,2000,3,0,'science_medic_ability_01',' ','medical',5000,20000,' ',0,' ',' ','none',' ','private_medic_ability_2','healing_ability=10,medical_foraging=15',' ',' ',1,0),
 (63,'science_medic_ability_03','science_medic_ability_02','fourByFour',0,0,0,0,3000,4,0,'science_medic_ability_02',' ','medical',10000,30000,' ',0,' ',' ','none',' ','private_medic_ability_3','healing_ability=10,medical_foraging=15',' ',' ',1,0),
 (64,'science_medic_ability_04','science_medic_ability_03','fourByFour',0,1,0,0,4000,5,0,'science_medic_ability_03',' ','medical',15000,30000,' ',0,' ',' ','none',' ','private_medic_ability_4','healing_ability=10,medical_foraging=20',' ',' ',1,0),
 (65,'science_medic_crafting_01','science_medic','fourByFour',0,0,0,0,1000,2,0,'science_medic_novice',' ','crafting_medicine_general',500,2000,' ',0,' ',' ','none',' ','private_medic_crafting_1','medicine_assembly=10,medicine_experimentation=10','craftMedpackGroupA',' ',1,0),
 (66,'science_medic_crafting_02','science_medic_crafting_01','fourByFour',0,0,0,0,2000,3,0,'science_medic_crafting_01',' ','crafting_medicine_general',1000,6000,' ',0,' ',' ','none',' ','private_medic_crafting_2','medicine_assembly=10,medicine_experimentation=10','craftMedicineComponentGroupB,craftMedicineStimpackGroupB',' ',1,0),
 (67,'science_medic_crafting_03','science_medic_crafting_02','fourByFour',0,0,0,0,3000,4,0,'science_medic_crafting_02',' ','crafting_medicine_general',3000,12000,' ',0,' ',' ','none',' ','private_medic_crafting_3','medicine_assembly=10,medicine_experimentation=10','craftMedpackBGroupA,craftMedpackGroupB',' ',1,0),
 (68,'science_medic_crafting_04','science_medic_crafting_03','fourByFour',0,1,0,0,4000,5,0,'science_medic_crafting_03',' ','crafting_medicine_general',6000,17500,' ',0,' ',' ','none',' ','private_medic_crafting_4','medicine_assembly=10,medicine_experimentation=10','craftMedicineStimpackGroupC,craftMedicineComponentGroupD,craftMedpackBGroupB',' ',1,0),
 (69,'crafting',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (70,'crafting_artisan','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (71,'crafting_artisan_novice','crafting_artisan','fourByFour',0,1,0,0,100,15,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','private_artisan_novice,sample,survey','surveying=20,general_assembly=20,general_experimentation=20,clothing_customization=20,armor_customization=20','craftArtisanNewbieGroupA,craftArtisanNewbieGroupB,craftArtisanSurveyGroupA',' ',1,0),
 (72,'crafting_artisan_master','crafting_artisan','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_engineering_04,crafting_artisan_domestic_04,crafting_artisan_business_04,crafting_artisan_survey_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_artisan_master,customizeVehicle',' ','craftArtisanMasterGroupA,craftArtisanVehicle',' ',1,0),
 (73,'crafting_artisan_engineering_01','crafting_artisan','fourByFour',0,0,0,0,1000,2,0,'crafting_artisan_novice',' ','crafting_general',500,2000,' ',0,' ',' ','none',' ','private_artisan_engineering_1','general_assembly=10,general_experimentation=10,armor_customization=20','craftArtisanEngineeringGroupA,craftArtisanToolGroupA',' ',1,0),
 (74,'crafting_artisan_engineering_02','crafting_artisan_engineering_01','fourByFour',0,0,0,0,2000,3,0,'crafting_artisan_engineering_01',' ','crafting_general',1000,6000,' ',0,' ',' ','none',' ','private_artisan_engineering_2','general_assembly=10,general_experimentation=10,armor_customization=20','craftArtisanEngineeringGroupB',' ',1,0),
 (75,'crafting_artisan_engineering_03','crafting_artisan_engineering_02','fourByFour',0,0,0,0,3000,4,0,'crafting_artisan_engineering_02',' ','crafting_general',3000,12000,' ',0,' ',' ','none',' ','private_artisan_engineering_3','general_assembly=10,general_experimentation=10,armor_customization=20','craftArtisanEngineeringGroupC',' ',1,0),
 (76,'crafting_artisan_engineering_04','crafting_artisan_engineering_03','fourByFour',0,1,0,0,4000,5,0,'crafting_artisan_engineering_03',' ','crafting_general',6000,50000,' ',0,' ',' ','none',' ','private_artisan_engineering_4','general_assembly=10,general_experimentation=10,armor_customization=20','craftArtisanEngineeringGroupD',' ',1,0),
 (77,'crafting_artisan_domestic_01','crafting_artisan','fourByFour',0,0,0,0,1000,2,0,'crafting_artisan_novice',' ','crafting_general',500,2000,' ',0,' ',' ','none',' ','private_artisan_domestic_1','general_assembly=10,general_experimentation=10,clothing_customization=20','craftArtisanDomesticGroupA',' ',1,0),
 (78,'crafting_artisan_domestic_02','crafting_artisan_domestic_01','fourByFour',0,0,0,0,2000,3,0,'crafting_artisan_domestic_01',' ','crafting_general',1000,6000,' ',0,' ',' ','none',' ','private_artisan_domestic_2','general_assembly=10,general_experimentation=10,clothing_customization=20','craftArtisanDomesticGroupB',' ',1,0),
 (79,'crafting_artisan_domestic_03','crafting_artisan_domestic_02','fourByFour',0,0,0,0,3000,4,0,'crafting_artisan_domestic_02',' ','crafting_general',3000,12000,' ',0,' ',' ','none',' ','private_artisan_domestic_3','general_assembly=10,general_experimentation=10,clothing_customization=20','craftArtisanDomesticGroupC',' ',1,0),
 (80,'crafting_artisan_domestic_04','crafting_artisan_domestic_03','fourByFour',0,1,0,0,4000,5,0,'crafting_artisan_domestic_03',' ','crafting_general',6000,50000,' ',0,' ',' ','none',' ','private_artisan_domestic_4','general_assembly=10,general_experimentation=10,clothing_customization=20','craftArtisanDomesticGroupD',' ',1,0),
 (81,'crafting_artisan_business_01','crafting_artisan','fourByFour',0,0,0,0,1000,2,0,'crafting_artisan_novice',' ','crafting_general',500,2000,' ',0,' ',' ','none',' ','private_artisan_business_1,access_fee',' ',' ',' ',1,0),
 (82,'crafting_artisan_business_02','crafting_artisan_business_01','fourByFour',0,0,0,0,2000,3,0,'crafting_artisan_business_01',' ','crafting_general',1000,6000,' ',0,' ',' ','none',' ','private_artisan_business_2,premium_auctions',' ',' ',' ',1,0),
 (83,'crafting_artisan_business_03','crafting_artisan_business_02','fourByFour',0,0,0,0,3000,4,0,'crafting_artisan_business_02',' ','crafting_general',3000,12000,' ',0,' ',' ','none',' ','private_artisan_business_3','manage_vendor=1,hiring=10,vendor_item_limit=100',' ',' ',1,0),
 (84,'crafting_artisan_business_04','crafting_artisan_business_03','fourByFour',0,1,0,0,4000,5,0,'crafting_artisan_business_03',' ','crafting_general',6000,50000,' ',0,' ',' ','none',' ','private_artisan_business_4','manage_vendor=1,hiring=10,vendor_item_limit=150',' ',' ',1,0),
 (85,'crafting_artisan_survey_01','crafting_artisan','fourByFour',0,0,0,0,1000,2,0,'crafting_artisan_novice',' ','resource_harvesting_inorganic',500,5000,' ',0,' ',' ','none',' ','private_artisan_survey_1','surveying=15',' ',' ',1,0),
 (86,'crafting_artisan_survey_02','crafting_artisan_survey_01','fourByFour',0,0,0,0,2000,3,0,'crafting_artisan_survey_01',' ','resource_harvesting_inorganic',2500,10000,' ',0,' ',' ','none',' ','private_artisan_survey_2','surveying=20',' ',' ',1,0),
 (87,'crafting_artisan_survey_03','crafting_artisan_survey_02','fourByFour',0,0,0,0,3000,4,0,'crafting_artisan_survey_02',' ','resource_harvesting_inorganic',5000,20000,' ',0,' ',' ','none',' ','private_artisan_survey_3','surveying=20',' ',' ',1,0),
 (88,'crafting_artisan_survey_04','crafting_artisan_survey_03','fourByFour',0,1,0,0,4000,5,0,'crafting_artisan_survey_03',' ','resource_harvesting_inorganic',10000,20000,' ',0,' ',' ','none',' ','private_artisan_survey_4','surveying=25',' ',' ',1,0),
 (89,'combat',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (90,'combat_brawler','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (91,'combat_brawler_novice','combat_brawler','fourByFour',0,1,0,0,100,15,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','private_brawler_novice,polearmLunge1,unarmedLunge1,melee1hLunge1,melee2hLunge1,taunt,warcry1,intimidate1,berserk1,cert_knife_dagger,centerOfBeing','unarmed_accuracy=10,unarmed_damage=15,unarmed_speed=5,polearm_accuracy=10,polearm_speed=5,onehandmelee_accuracy=10,onehandmelee_speed=5,twohandmelee_accuracy=10,twohandmelee_speed=5,private_onehandmelee_combat_difficulty=100,private_twohandmelee_combat_difficulty=100,private_unarmed_combat_difficulty=100,private_polearm_combat_difficulty=100,taunt=10,unarmed_center_of_being_efficacy=10,polearm_center_of_being_efficacy=10,onehandmelee_center_of_being_efficacy=10,twohandmelee_center_of_being_efficacy=10,center_of_being_duration_unarmed=5,center_of_being_duration_onehandmelee=5,center_of_being_duration_twohandmelee=5,center_of_being_duration_polearm=5',' ',' ',1,0),
 (92,'combat_brawler_master','combat_brawler','fourByFour',0,1,0,0,5000,6,0,'combat_brawler_unarmed_04,combat_brawler_1handmelee_04,combat_brawler_2handmelee_04,combat_brawler_polearm_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_brawler_master,polearmLunge2,unarmedLunge2,melee1hLunge2,melee2hLunge2,warcry2,intimidate2,berserk2','warcry=20,intimidate=20,berserk=20,unarmed_accuracy=5,unarmed_speed=5,onehandmelee_speed=5,onehandmelee_accuracy=5,twohandmelee_speed=5,twohandmelee_accuracy=5,polearm_speed=5,polearm_accuracy=5,melee_defense=5,ranged_defense=5,private_onehandmelee_combat_difficulty=100,private_twohandmelee_combat_difficulty=100,private_unarmed_combat_difficulty=100,private_polearm_combat_difficulty=100,taunt=30,polearm_toughness=5,onehandmelee_toughness=5,twohandmelee_toughness=5,unarmed_toughness=5,unarmed_center_of_being_efficacy=10,polearm_center_of_being_efficacy=10,onehandmelee_center_of_being_efficacy=10,twohandmelee_center_of_being_efficacy=10,center_of_being_duration_onehandmelee=5,center_of_being_duration_twohandmelee=5,center_of_being_duration_polearm=5',' ',' ',1,0),
 (93,'combat_brawler_unarmed_01','combat_brawler','fourByFour',0,0,0,0,1000,2,0,'combat_brawler_novice',' ','combat_meleespecialize_unarmed',1000,10000,' ',0,' ',' ','none',' ','private_brawler_unarmed_1,unarmedHit1','unarmed_speed=5,unarmed_accuracy=10,private_unarmed_combat_difficulty=100,unarmed_damage=5,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (94,'combat_brawler_unarmed_02','combat_brawler_unarmed_01','fourByFour',0,0,0,0,2000,3,0,'combat_brawler_unarmed_01',' ','combat_meleespecialize_unarmed',5000,30000,' ',0,' ',' ','none',' ','private_brawler_unarmed_2,unarmedStun1','unarmed_speed=5,unarmed_accuracy=10,private_unarmed_combat_difficulty=100,unarmed_damage=10,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (95,'combat_brawler_unarmed_03','combat_brawler_unarmed_02','fourByFour',0,0,0,0,3000,4,0,'combat_brawler_unarmed_02',' ','combat_meleespecialize_unarmed',15000,140000,' ',0,' ',' ','none',' ','private_brawler_unarmed_3,unarmedBlind1','unarmed_speed=5,unarmed_accuracy=10,private_unarmed_combat_difficulty=100,unarmed_toughness=10,unarmed_damage=10,unarmed_center_of_being_efficacy=5,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (96,'combat_brawler_unarmed_04','combat_brawler_unarmed_03','fourByFour',0,1,0,0,4000,5,0,'combat_brawler_unarmed_03',' ','combat_meleespecialize_unarmed',70000,200000,' ',0,' ',' ','none',' ','private_brawler_unarmed_4,unarmedSpinAttack1','unarmed_speed=5,unarmed_accuracy=10,melee_defense=2,private_unarmed_combat_difficulty=100,unarmed_toughness=10,unarmed_damage=10,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (97,'combat_brawler_1handmelee_01','combat_brawler','fourByFour',0,0,0,0,1000,2,0,'combat_brawler_novice',' ','combat_meleespecialize_onehand',1000,10000,' ',0,' ',' ','none',' ','private_brawler_1hand_1,melee1hHit1,cert_sword_01,cert_baton_gaderiffi,cert_sword_02','onehandmelee_speed=5,onehandmelee_accuracy=10,private_onehandmelee_combat_difficulty=100,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (98,'combat_brawler_1handmelee_02','combat_brawler_1handmelee_01','fourByFour',0,0,0,0,2000,3,0,'combat_brawler_1handmelee_01',' ','combat_meleespecialize_onehand',5000,30000,' ',0,' ',' ','none',' ','private_brawler_1hand_2,melee1hBodyHit1,cert_knife_vibroblade','onehandmelee_speed=5,onehandmelee_accuracy=10,private_onehandmelee_combat_difficulty=100,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (99,'combat_brawler_1handmelee_03','combat_brawler_1handmelee_02','fourByFour',0,0,0,0,3000,4,0,'combat_brawler_1handmelee_02',' ','combat_meleespecialize_onehand',15000,140000,' ',0,' ',' ','none',' ','private_brawler_1hand_3,melee1hDizzyHit1,cert_sword_blade_ryyk','onehandmelee_speed=5,onehandmelee_accuracy=10,private_onehandmelee_combat_difficulty=100,onehandmelee_toughness=10,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (100,'combat_brawler_1handmelee_04','combat_brawler_1handmelee_03','fourByFour',0,1,0,0,4000,5,0,'combat_brawler_1handmelee_03',' ','combat_meleespecialize_onehand',70000,200000,' ',0,' ',' ','none',' ','private_brawler_1hand_4,melee1hSpinAttack1,cert_sword_blade_rantok','onehandmelee_speed=5,onehandmelee_accuracy=10,private_onehandmelee_combat_difficulty=100,onehandmelee_toughness=10,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (101,'combat_brawler_2handmelee_01','combat_brawler','fourByFour',0,0,0,0,1000,2,0,'combat_brawler_novice',' ','combat_meleespecialize_twohand',1000,10000,' ',0,' ',' ','none',' ','private_brawler_2hand_1,melee2hHit1,cert_sword_2h_axe','twohandmelee_speed=5,twohandmelee_accuracy=10,private_twohandmelee_combat_difficulty=100,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (102,'combat_brawler_2handmelee_02','combat_brawler_2handmelee_01','fourByFour',0,0,0,0,2000,3,0,'combat_brawler_2handmelee_01',' ','combat_meleespecialize_twohand',5000,30000,' ',0,' ',' ','none',' ','private_brawler_2hand_2,melee2hHeadHit1,cert_sword_2h_katana','twohandmelee_speed=5,twohandmelee_accuracy=10,private_twohandmelee_combat_difficulty=100,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (103,'combat_brawler_2handmelee_03','combat_brawler_2handmelee_02','fourByFour',0,0,0,0,3000,4,0,'combat_brawler_2handmelee_02',' ','combat_meleespecialize_twohand',15000,140000,' ',0,' ',' ','none',' ','private_brawler_2hand_3,melee2hSweep1,cert_axe_vibro','twohandmelee_speed=5,twohandmelee_accuracy=10,private_twohandmelee_combat_difficulty=100,twohandmelee_toughness=10,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (104,'combat_brawler_2handmelee_04','combat_brawler_2handmelee_03','fourByFour',0,1,0,0,4000,5,0,'combat_brawler_2handmelee_03',' ','combat_meleespecialize_twohand',70000,200000,' ',0,' ',' ','none',' ','private_brawler_2hand_4,melee2hSpinAttack1,cert_sword_2h_cleaver','twohandmelee_speed=5,twohandmelee_accuracy=10,private_twohandmelee_combat_difficulty=100,twohandmelee_toughness=10,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (105,'combat_brawler_polearm_01','combat_brawler','fourByFour',0,0,0,0,1000,2,0,'combat_brawler_novice',' ','combat_meleespecialize_polearm',1000,10000,' ',0,' ',' ','none',' ','private_brawler_polearm_1,polearmHit1,cert_lance_staff_wood_s2,cert_lance_staff_metal','polearm_speed=5,polearm_accuracy=10,private_polearm_combat_difficulty=100,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (106,'combat_brawler_polearm_02','combat_brawler_polearm_01','fourByFour',0,0,0,0,2000,3,0,'combat_brawler_polearm_01',' ','combat_meleespecialize_polearm',5000,30000,' ',0,' ',' ','none',' ','private_brawler_polearm_2,polearmLegHit1,cert_lance_controllerfp','polearm_speed=5,polearm_accuracy=10,private_polearm_combat_difficulty=100,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (107,'combat_brawler_polearm_03','combat_brawler_polearm_02','fourByFour',0,0,0,0,3000,4,0,'combat_brawler_polearm_02',' ','combat_meleespecialize_polearm',15000,140000,' ',0,' ',' ','none',' ','private_brawler_polearm_3,polearmStun1,cert_lance_vibro_axe','polearm_speed=5,polearm_accuracy=10,private_polearm_combat_difficulty=100,polearm_toughness=4,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (108,'combat_brawler_polearm_04','combat_brawler_polearm_03','fourByFour',0,1,0,0,4000,5,0,'combat_brawler_polearm_03',' ','combat_meleespecialize_polearm',70000,200000,' ',0,' ',' ','none',' ','private_brawler_polearm_4,polearmSpinAttack1','polearm_speed=5,polearm_accuracy=10,private_polearm_combat_difficulty=100,polearm_toughness=4,center_of_being_duration_polearm=1,polearm_center_of_being_efficacy=5',' ',' ',1,0),
 (109,'combat_marksman','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (110,'combat_marksman_novice','combat_marksman','fourByFour',0,1,0,0,100,15,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','private_marksman_novice,pointBlankArea1,pointBlankSingle1,overChargeShot1,cert_rifle_dlt20,cert_pistol_d18,cert_carbine_dh17','pistol_accuracy=10,pistol_speed=5,rifle_accuracy=10,rifle_speed=5,carbine_speed=5,carbine_accuracy=10,private_rifle_combat_difficulty=100,private_carbine_combat_difficulty=100,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (111,'combat_marksman_master','combat_marksman','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_rifle_04,combat_marksman_pistol_04,combat_marksman_carbine_04,combat_marksman_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_marksman_master,overChargeShot2','pistol_accuracy=10,pistol_speed=5,rifle_accuracy=10,rifle_speed=5,carbine_speed=5,carbine_accuracy=10,ranged_defense=5,private_rifle_combat_difficulty=100,private_carbine_combat_difficulty=100,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (112,'combat_marksman_rifle_01','combat_marksman','fourByFour',0,0,0,0,1000,2,0,'combat_marksman_novice',' ','combat_rangedspecialize_rifle',1000,10000,' ',0,' ',' ','none',' ','private_marksman_rifle_1,headShot1,cert_rifle_dlt20a,cert_rifle_tusken','rifle_accuracy=10,rifle_speed=5,private_rifle_combat_difficulty=100,rifle_concealment_chance=5',' ',' ',1,0),
 (113,'combat_marksman_rifle_02','combat_marksman_rifle_01','fourByFour',0,0,0,0,2000,3,0,'combat_marksman_rifle_01',' ','combat_rangedspecialize_rifle',5000,30000,' ',0,' ',' ','none',' ','private_marksman_rifle_2,takeCover,cert_rifle_sg82,cert_rifle_laser','rifle_accuracy=10,rifle_speed=5,private_rifle_combat_difficulty=100,rifle_concealment_chance=5',' ',' ',1,0),
 (114,'combat_marksman_rifle_03','combat_marksman_rifle_02','fourByFour',0,0,0,0,3000,4,0,'combat_marksman_rifle_02',' ','combat_rangedspecialize_rifle',15000,140000,' ',0,' ',' ','none',' ','private_marksman_rifle_3,headShot2,cert_rifle_spraystick','rifle_accuracy=10,rifle_speed=5,private_rifle_combat_difficulty=100,rifle_concealment_chance=5',' ',' ',1,0),
 (115,'combat_marksman_rifle_04','combat_marksman_rifle_03','fourByFour',0,1,0,0,4000,5,0,'combat_marksman_rifle_03',' ','combat_rangedspecialize_rifle',70000,200000,' ',0,' ',' ','none',' ','private_marksman_rifle_4,mindShot1,cert_rifle_jawa_ion,cert_rifle_e11','rifle_accuracy=10,rifle_speed=5,ranged_defense=2,private_rifle_combat_difficulty=100,rifle_concealment_chance=5',' ',' ',1,0),
 (116,'combat_marksman_pistol_01','combat_marksman','fourByFour',0,0,0,0,1000,2,0,'combat_marksman_novice',' ','combat_rangedspecialize_pistol',1000,10000,' ',0,' ',' ','none',' ','private_marksman_pistol_1,bodyShot1,cert_pistol_dl44,cert_pistol_dl44_metal','pistol_accuracy=10,pistol_speed=5,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (117,'combat_marksman_pistol_02','combat_marksman_pistol_01','fourByFour',0,0,0,0,2000,3,0,'combat_marksman_pistol_01',' ','combat_rangedspecialize_pistol',5000,30000,' ',0,' ',' ','none',' ','private_marksman_pistol_2,rollShot,diveShot,kipUpShot,cert_pistol_scout_blaster,cert_pistol_dh17','pistol_accuracy=10,pistol_speed=5,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (118,'combat_marksman_pistol_03','combat_marksman_pistol_02','fourByFour',0,0,0,0,3000,4,0,'combat_marksman_pistol_02',' ','combat_rangedspecialize_pistol',15000,140000,' ',0,' ',' ','none',' ','private_marksman_pistol_3,bodyShot2,cert_pistol_striker,cert_pistol_power5','pistol_accuracy=10,pistol_speed=5,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (119,'combat_marksman_pistol_04','combat_marksman_pistol_03','fourByFour',0,1,0,0,4000,5,0,'combat_marksman_pistol_03',' ','combat_rangedspecialize_pistol',70000,200000,' ',0,' ',' ','none',' ','private_marksman_pistol_4,healthShot1,cert_pistol_srcombat,cert_pistol_tangle,cert_pistol_fwg5','pistol_accuracy=10,pistol_speed=5,ranged_defense=2,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (120,'combat_marksman_carbine_01','combat_marksman','fourByFour',0,0,0,0,1000,2,0,'combat_marksman_novice',' ','combat_rangedspecialize_carbine',1000,10000,' ',0,' ',' ','none',' ','private_marksman_carbine_1,legShot1,cert_carbine_dh17_snubnose','carbine_speed=5,carbine_accuracy=10,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (121,'combat_marksman_carbine_02','combat_marksman_carbine_01','fourByFour',0,0,0,0,2000,3,0,'combat_marksman_carbine_01',' ','combat_rangedspecialize_carbine',5000,30000,' ',0,' ',' ','none',' ','private_marksman_carbine_2,fullAutoSingle1,cert_carbine_e11','carbine_speed=5,carbine_accuracy=10,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (122,'combat_marksman_carbine_03','combat_marksman_carbine_02','fourByFour',0,0,0,0,3000,4,0,'combat_marksman_carbine_02',' ','combat_rangedspecialize_carbine',15000,140000,' ',0,' ',' ','none',' ','private_marksman_carbine_3,legShot2,cert_carbine_laser','carbine_speed=5,carbine_accuracy=10,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (123,'combat_marksman_carbine_04','combat_marksman_carbine_03','fourByFour',0,1,0,0,4000,5,0,'combat_marksman_carbine_03',' ','combat_rangedspecialize_carbine',70000,200000,' ',0,' ',' ','none',' ','private_marksman_carbine_4,actionShot1,cert_carbine_dxr6,cert_carbine_ee3','carbine_speed=5,carbine_accuracy=10,ranged_defense=2,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (124,'combat_marksman_support_01','combat_marksman','fourByFour',0,0,0,0,1000,2,0,'combat_marksman_novice',' ','combat_general',300,170000,' ',0,' ',' ','none',' ','private_marksman_support_1,threatenShot,aim','ranged_defense=2,aim=10',' ',' ',1,0),
 (125,'combat_marksman_support_02','combat_marksman_support_01','fourByFour',0,0,0,0,2000,3,0,'combat_marksman_support_01',' ','combat_general',2250,170000,' ',0,' ',' ','none',' ','private_marksman_support_2,tumbleToProne,tumbleToKneeling,tumbleToStanding','melee_defense=2,aim=10',' ',' ',1,0),
 (126,'combat_marksman_support_03','combat_marksman_support_02','fourByFour',0,0,0,0,3000,4,0,'combat_marksman_support_02',' ','combat_general',6000,170000,' ',0,' ',' ','none',' ','private_marksman_support_3,warningShot','ranged_defense=2,aim=5',' ',' ',1,0),
 (127,'combat_marksman_support_04','combat_marksman_support_03','fourByFour',0,1,0,0,4000,5,0,'combat_marksman_support_03',' ','combat_general',22000,170000,' ',0,' ',' ','none',' ','private_marksman_support_4,suppressionFire1','alert=10,ranged_defense=2,aim=5',' ',' ',1,0),
 (128,'combat_rifleman','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (129,'combat_rifleman_novice','combat_rifleman','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_rifle_04',' ','combat_rangedspecialize_rifle',125000,350000,' ',0,' ',' ','none',' ','private_rifle_novice,strafeShot1,cert_rifle_t21','rifle_accuracy=5,rifle_speed=5,private_rifle_combat_difficulty=100,block=10,rifle_concealment_chance=15',' ',' ',1,0),
 (130,'combat_rifleman_master','combat_rifleman','fourByFour',0,1,0,0,10000,1,0,'combat_rifleman_accuracy_04,combat_rifleman_speed_04,combat_rifleman_ability_04,combat_rifleman_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_rifle_master,strafeShot2,ranged_damage_mitigation_3','rifle_accuracy=40,rifle_speed=20,rifle_hit_while_moving=10,rifle_aim=40,ranged_defense=15,private_rifle_combat_difficulty=100,block=10,rifle_concealment_chance=5',' ',' ',1,0),
 (131,'combat_rifleman_accuracy_01','combat_rifleman','fourByFour',0,0,0,0,6000,5,0,'combat_rifleman_novice',' ','combat_rangedspecialize_rifle',175000,500000,' ',0,' ',' ','none',' ','private_rifle_accuracy_1,mindShot2','rifle_accuracy=10,rifle_aim=15,private_rifle_combat_difficulty=125,rifle_concealment_chance=15',' ',' ',1,0),
 (132,'combat_rifleman_accuracy_02','combat_rifleman_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_rifleman_accuracy_01',' ','combat_rangedspecialize_rifle',250000,700000,' ',0,' ',' ','none',' ','private_rifle_accuracy_2,headShot3','rifle_accuracy=15,rifle_aim=15,private_rifle_combat_difficulty=100,rifle_concealment_chance=15',' ',' ',1,0),
 (133,'combat_rifleman_accuracy_03','combat_rifleman_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_rifleman_accuracy_02',' ','combat_rangedspecialize_rifle',350000,900000,' ',0,' ',' ','none',' ','private_rifle_accuracy_3,surpriseShot','rifle_accuracy=20,rifle_aim=15,private_rifle_combat_difficulty=100,rifle_concealment_chance=15',' ',' ',1,0),
 (134,'combat_rifleman_accuracy_04','combat_rifleman_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_rifleman_accuracy_03',' ','combat_rangedspecialize_rifle',450000,900000,' ',0,' ',' ','none',' ','private_rifle_accuracy_4,sniperShot','rifle_accuracy=20,rifle_aim=15,private_rifle_combat_difficulty=125,rifle_concealment_chance=15',' ',' ',1,0),
 (135,'combat_rifleman_speed_01','combat_rifleman','fourByFour',0,0,0,0,6000,5,0,'combat_rifleman_novice',' ','combat_rangedspecialize_rifle',175000,500000,' ',0,' ',' ','none',' ','private_rifle_speed_1,concealShot,ranged_damage_mitigation_1','ranged_defense=10,take_cover=20,private_rifle_combat_difficulty=125',' ',' ',1,0),
 (136,'combat_rifleman_speed_02','combat_rifleman_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_rifleman_speed_01',' ','combat_rangedspecialize_rifle',250000,700000,' ',0,' ',' ','none',' ','private_rifle_speed_2','ranged_defense=10,take_cover=20,private_rifle_combat_difficulty=100',' ',' ',1,0),
 (137,'combat_rifleman_speed_03','combat_rifleman_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_rifleman_speed_02',' ','combat_rangedspecialize_rifle',350000,900000,' ',0,' ',' ','none',' ','private_rifle_speed_3,sneak,ranged_damage_mitigation_2','ranged_defense=10,take_cover=20,private_rifle_combat_difficulty=100',' ',' ',1,0),
 (138,'combat_rifleman_speed_04','combat_rifleman_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_rifleman_speed_03',' ','combat_rangedspecialize_rifle',450000,900000,' ',0,' ',' ','none',' ','private_rifle_speed_4','ranged_defense=10,take_cover=20,private_rifle_combat_difficulty=125',' ',' ',1,0),
 (139,'combat_rifleman_ability_01','combat_rifleman','fourByFour',0,0,0,0,6000,5,0,'combat_rifleman_novice',' ','combat_rangedspecialize_rifle',175000,500000,' ',0,' ',' ','none',' ','private_rifle_ability_1,flushingShot1','block=15,private_rifle_combat_difficulty=125',' ',' ',1,0),
 (140,'combat_rifleman_ability_02','combat_rifleman_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_rifleman_ability_01',' ','combat_rangedspecialize_rifle',250000,700000,' ',0,' ',' ','none',' ','private_rifle_ability_2,startleShot1,cert_rifle_tenloss_dxr6_disruptor_loot,cert_rifle_tenloss_disruptor','block=15,private_rifle_combat_difficulty=100',' ',' ',1,0),
 (141,'combat_rifleman_ability_03','combat_rifleman_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_rifleman_ability_02',' ','combat_rangedspecialize_rifle',350000,900000,' ',0,' ',' ','none',' ','private_rifle_ability_3,flushingShot2','block=15,posture_change_up_defense=30,stun_defense=10,blind_defense=10,dizzy_defense=10,private_rifle_combat_difficulty=100',' ',' ',1,0),
 (142,'combat_rifleman_ability_04','combat_rifleman_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_rifleman_ability_03',' ','combat_rangedspecialize_rifle',450000,900000,' ',0,' ',' ','none',' ','private_rifle_ability_4,startleShot2','block=15,ranged_defense=15,private_rifle_combat_difficulty=125',' ',' ',1,0),
 (143,'combat_rifleman_support_01','combat_rifleman','fourByFour',0,0,0,0,6000,5,0,'combat_rifleman_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','private_rifle_support_1,flurryShot1','melee_defense=10,rifle_speed=10,private_rifle_combat_difficulty=125',' ',' ',1,0),
 (144,'combat_rifleman_support_02','combat_rifleman_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_rifleman_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ','private_rifle_support_2','melee_defense=10,rifle_speed=10,private_rifle_combat_difficulty=100',' ',' ',1,0),
 (145,'combat_rifleman_support_03','combat_rifleman_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_rifleman_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','private_rifle_support_3,flurryShot2,cert_rifle_berserker','melee_defense=10,rifle_speed=10,private_rifle_combat_difficulty=100',' ',' ',1,0),
 (146,'combat_rifleman_support_04','combat_rifleman_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_rifleman_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ','private_rifle_support_4','melee_defense=10,rifle_speed=10,private_rifle_combat_difficulty=125',' ',' ',1,0),
 (147,'combat_pistol','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (148,'combat_pistol_novice','combat_pistol','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_pistol_04',' ','combat_rangedspecialize_pistol',125000,350000,' ',0,' ',' ','none',' ','private_pistol_novice,healthShot2,cert_pistol_dx2,cert_pistol_republic_blaster','pistol_accuracy=5,pistol_speed=5,private_pistol_combat_difficulty=100,dodge=10',' ',' ',1,0),
 (149,'combat_pistol_master','combat_pistol','fourByFour',0,1,0,0,10000,1,0,'combat_pistol_accuracy_04,combat_pistol_speed_04,combat_pistol_ability_04,combat_pistol_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_pistol_master,multiTargetPistolShot,disarmingShot2,ranged_damage_mitigation_3,cert_pistol_de10','pistol_accuracy=10,pistol_speed=20,pistol_hit_while_moving=10,pistol_aim=4,ranged_defense=5,melee_defense=5,private_pistol_combat_difficulty=100,dodge=25',' ',' ',1,0),
 (150,'combat_pistol_accuracy_01','combat_pistol','fourByFour',0,0,0,0,6000,5,0,'combat_pistol_novice',' ','combat_rangedspecialize_pistol',175000,500000,' ',0,' ',' ','none',' ','private_pistol_accuracy_1,pointBlankSingle2','private_pistol_combat_difficulty=125,dodge=15',' ',' ',1,0),
 (151,'combat_pistol_accuracy_02','combat_pistol_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_pistol_accuracy_01',' ','combat_rangedspecialize_pistol',250000,700000,' ',0,' ',' ','none',' ','private_pistol_accuracy_2','dodge=15,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (152,'combat_pistol_accuracy_03','combat_pistol_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_pistol_accuracy_02',' ','combat_rangedspecialize_pistol',350000,900000,' ',0,' ',' ','none',' ','private_pistol_accuracy_3,bodyShot3','dodge=20,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (153,'combat_pistol_accuracy_04','combat_pistol_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_pistol_accuracy_03',' ','combat_rangedspecialize_pistol',450000,900000,' ',0,' ',' ','none',' ','private_pistol_accuracy_4,pointBlankArea2','dodge=20,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (154,'combat_pistol_speed_01','combat_pistol','fourByFour',0,0,0,0,6000,5,0,'combat_pistol_novice',' ','combat_rangedspecialize_pistol',175000,500000,' ',0,' ',' ','none',' ','private_pistol_speed_1','pistol_accuracy=10,pistol_hit_while_moving=5,pistol_aim=3,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (155,'combat_pistol_speed_02','combat_pistol_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_pistol_speed_01',' ','combat_rangedspecialize_pistol',250000,700000,' ',0,' ',' ','none',' ','private_pistol_speed_2','pistol_accuracy=5,pistol_hit_while_moving=5,pistol_aim=3,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (156,'combat_pistol_speed_03','combat_pistol_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_pistol_speed_02',' ','combat_rangedspecialize_pistol',350000,900000,' ',0,' ',' ','none',' ','private_pistol_speed_3','pistol_accuracy=10,pistol_hit_while_moving=5,pistol_aim=3,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (157,'combat_pistol_speed_04','combat_pistol_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_pistol_speed_03',' ','combat_rangedspecialize_pistol',450000,900000,' ',0,' ',' ','none',' ','private_pistol_speed_4','pistol_accuracy=5,pistol_hit_while_moving=5,pistol_aim=3,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (158,'combat_pistol_ability_01','combat_pistol','fourByFour',0,0,0,0,6000,5,0,'combat_pistol_novice',' ','combat_rangedspecialize_pistol',175000,500000,' ',0,' ',' ','none',' ','private_pistol_ability_1,disarmingShot1,ranged_damage_mitigation_1','stun_defense=40,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (159,'combat_pistol_ability_02','combat_pistol_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_pistol_ability_01',' ','combat_rangedspecialize_pistol',250000,700000,' ',0,' ',' ','none',' ','private_pistol_ability_2,doubleTap,cert_pistol_geonosian_sonic_blaster_loot,cert_geo_sonic_blaster','blind_defense=40,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (160,'combat_pistol_ability_03','combat_pistol_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_pistol_ability_02',' ','combat_rangedspecialize_pistol',350000,900000,' ',0,' ',' ','none',' ','private_pistol_ability_3,stoppingShot,ranged_damage_mitigation_2','dizzy_defense=40,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (161,'combat_pistol_ability_04','combat_pistol_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_pistol_ability_03',' ','combat_rangedspecialize_pistol',450000,900000,' ',0,' ',' ','none',' ','private_pistol_ability_4,fanShot','posture_change_down_defense=20,knockdown_defense=50,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (162,'combat_pistol_support_01','combat_pistol','fourByFour',0,0,0,0,6000,5,0,'combat_pistol_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','private_pistol_defense_1,pistolMeleeDefense1','melee_defense=10,pistol_speed=6,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (163,'combat_pistol_support_02','combat_pistol_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_pistol_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ','private_pistol_defense_2','melee_defense=10,pistol_speed=6,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (164,'combat_pistol_support_03','combat_pistol_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_pistol_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','private_pistol_defense_3,pistolMeleeDefense2','melee_defense=10,pistol_speed=6,pistol_accuracy_while_standing=15,private_pistol_combat_difficulty=100',' ',' ',1,0),
 (165,'combat_pistol_support_04','combat_pistol_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_pistol_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ','private_pistol_defense_4','melee_defense=10,pistol_speed=6,private_pistol_combat_difficulty=125',' ',' ',1,0),
 (166,'combat_carbine','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (167,'combat_carbine_novice','combat_carbine','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_carbine_04',' ','combat_rangedspecialize_carbine',125000,350000,' ',0,' ',' ','none',' ','private_carbine_novice,actionShot2,fullAutoSingle2,cert_carbine_elite,cert_carbine_nym_slugthrower','carbine_speed=5,carbine_accuracy=5,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (168,'combat_carbine_master','combat_carbine','fourByFour',0,1,0,0,10000,1,0,'combat_carbine_support_04,combat_carbine_speed_04,combat_carbine_ability_04,combat_carbine_accuracy_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_carbine_master,ranged_damage_mitigation_3','carbine_speed=10,carbine_accuracy=20,carbine_hit_while_moving=10,carbine_aim=25,ranged_defense=25,private_carbine_combat_difficulty=100,counterattack=25',' ',' ',1,0),
 (169,'combat_carbine_accuracy_01','combat_carbine','fourByFour',0,0,0,0,6000,5,0,'combat_carbine_novice',' ','combat_rangedspecialize_carbine',175000,500000,' ',0,' ',' ','none',' ','private_carbine_accuracy_1,scatterShot1','carbine_speed=5,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (170,'combat_carbine_accuracy_02','combat_carbine_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_carbine_accuracy_01',' ','combat_rangedspecialize_carbine',250000,700000,' ',0,' ',' ','none',' ','private_carbine_accuracy_2,wildShot1','carbine_speed=5,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (171,'combat_carbine_accuracy_03','combat_carbine_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_carbine_accuracy_02',' ','combat_rangedspecialize_carbine',350000,900000,' ',0,' ',' ','none',' ','private_carbine_accuracy_3,scatterShot2','carbine_speed=5,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (172,'combat_carbine_accuracy_04','combat_carbine_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_carbine_accuracy_03',' ','combat_rangedspecialize_carbine',450000,900000,' ',0,' ',' ','none',' ','private_carbine_accuracy_4,wildShot2','carbine_speed=5,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (173,'combat_carbine_speed_01','combat_carbine','fourByFour',0,0,0,0,6000,5,0,'combat_carbine_novice',' ','combat_rangedspecialize_carbine',175000,500000,' ',0,' ',' ','none',' ','private_carbine_speed_1,legShot3','carbine_accuracy=5,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (174,'combat_carbine_speed_02','combat_carbine_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_carbine_speed_01',' ','combat_rangedspecialize_carbine',250000,700000,' ',0,' ',' ','none',' ','private_carbine_speed_2','carbine_accuracy=10,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (175,'combat_carbine_speed_03','combat_carbine_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_carbine_speed_02',' ','combat_rangedspecialize_carbine',350000,900000,' ',0,' ',' ','none',' ','private_carbine_speed_3,cripplingShot','carbine_accuracy=15,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (176,'combat_carbine_speed_04','combat_carbine_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_carbine_speed_03',' ','combat_rangedspecialize_carbine',450000,900000,' ',0,' ',' ','none',' ','private_carbine_speed_4','carbine_accuracy=25,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (177,'combat_carbine_ability_01','combat_carbine','fourByFour',0,0,0,0,6000,5,0,'combat_carbine_novice',' ','combat_rangedspecialize_carbine',175000,500000,' ',0,' ',' ','none',' ','private_carbine_ability_1,burstShot1,ranged_damage_mitigation_1','counterattack=20,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (178,'combat_carbine_ability_02','combat_carbine_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_carbine_ability_01',' ','combat_rangedspecialize_carbine',250000,700000,' ',0,' ',' ','none',' ','private_carbine_ability_2','knockdown_defense=15,intimidate_defense=25,counterattack=20,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (179,'combat_carbine_ability_03','combat_carbine_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_carbine_ability_02',' ','combat_rangedspecialize_carbine',350000,900000,' ',0,' ',' ','none',' ','private_carbine_ability_3,burstShot2,ranged_damage_mitigation_2','counterattack=20,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (180,'combat_carbine_ability_04','combat_carbine_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_carbine_ability_03',' ','combat_rangedspecialize_carbine',450000,900000,' ',0,' ',' ','none',' ','private_carbine_ability_4,suppressionFire2','counterattack=20,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (181,'combat_carbine_support_01','combat_carbine','fourByFour',0,0,0,0,6000,5,0,'combat_carbine_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','private_carbine_support_1,fullAutoArea1','carbine_hit_while_moving=5,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (182,'combat_carbine_support_02','combat_carbine_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_carbine_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ','private_carbine_support_2,chargeShot1','carbine_hit_while_moving=5,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (183,'combat_carbine_support_03','combat_carbine_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_carbine_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','private_carbine_support_3,fullAutoArea2','carbine_hit_while_moving=5,private_carbine_combat_difficulty=100',' ',' ',1,0),
 (184,'combat_carbine_support_04','combat_carbine_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_carbine_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ','private_carbine_support_4,chargeShot2','carbine_hit_while_moving=5,private_carbine_combat_difficulty=125',' ',' ',1,0),
 (185,'combat_unarmed','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (186,'combat_unarmed_novice','combat_unarmed','fourByFour',0,1,0,0,5000,6,0,'combat_brawler_unarmed_04',' ','combat_meleespecialize_unarmed',125000,350000,' ',0,' ',' ','none',' ','private_unarmed_novice,unarmedHit2,meditate,cert_vibroknuckler','unarmed_damage=70,combat_equillibrium=10,unarmed_speed=10,unarmed_accuracy=20,private_unarmed_combat_difficulty=100,meditate=15,unarmed_toughness=4,private_med_dot=5,unarmed_passive_defense=15,unarmed_center_of_being_efficacy=15,center_of_being_duration_unarmed=5',' ',' ',1,0),
 (187,'combat_unarmed_master','combat_unarmed','fourByFour',0,1,0,0,10000,1,0,'combat_unarmed_accuracy_04,combat_unarmed_speed_04,combat_unarmed_ability_04,combat_unarmed_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_unarmed_master,unarmedHit3,melee_damage_mitigation_3','unarmed_damage=70,combat_equillibrium=15,unarmed_speed=20,unarmed_accuracy=35,private_unarmed_combat_difficulty=100,meditate=25,private_med_dot=10,private_med_wound=10,unarmed_passive_defense=25,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=5',' ',' ',1,0),
 (188,'combat_unarmed_accuracy_01','combat_unarmed','fourByFour',0,0,0,0,6000,5,0,'combat_unarmed_novice',' ','combat_meleespecialize_unarmed',175000,500000,' ',0,' ',' ','none',' ','private_unarmed_accuarcy_1','private_unarmed_combat_difficulty=125,meditate=15,private_med_dot=5',' ',' ',1,0),
 (189,'combat_unarmed_accuracy_02','combat_unarmed_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_unarmed_accuracy_01',' ','combat_meleespecialize_unarmed',250000,700000,' ',0,' ',' ','none',' ','private_unarmed_accuarcy_2,powerBoost','private_unarmed_combat_difficulty=100,meditate=15,private_med_dot=10,private_med_wound=5',' ',' ',1,0),
 (190,'combat_unarmed_accuracy_03','combat_unarmed_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_unarmed_accuracy_02',' ','combat_meleespecialize_unarmed',350000,900000,' ',0,' ',' ','none',' ','private_unarmed_accuracy_3','private_unarmed_combat_difficulty=100,meditate=15,private_med_dot=10,private_med_wound=5',' ',' ',1,0),
 (191,'combat_unarmed_accuracy_04','combat_unarmed_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_unarmed_accuracy_03',' ','combat_meleespecialize_unarmed',450000,900000,' ',0,' ',' ','none',' ','private_unarmed_accuracy_4,forceOfWill','private_unarmed_combat_difficulty=100,meditate=15,private_med_dot=10,private_med_wound=5',' ',' ',1,0),
 (192,'combat_unarmed_speed_01','combat_unarmed','fourByFour',0,0,0,0,6000,5,0,'combat_unarmed_novice',' ','combat_meleespecialize_unarmed',175000,500000,' ',0,' ',' ','none',' ','private_unarmed_speed_1,unarmedKnockdown1,melee_damage_mitigation_1','combat_equillibrium=10,blind_defense=10,posture_change_down_defense=10,private_unarmed_combat_difficulty=125',' ',' ',1,0),
 (193,'combat_unarmed_speed_02','combat_unarmed_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_unarmed_speed_01',' ','combat_meleespecialize_unarmed',250000,700000,' ',0,' ',' ','none',' ','private_unarmed_speed_2','stun_defense=10,combat_equillibrium=10,posture_change_down_defense=10,private_unarmed_combat_difficulty=100,unarmed_toughness=15',' ',' ',1,0),
 (194,'combat_unarmed_speed_03','combat_unarmed_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_unarmed_speed_02',' ','combat_meleespecialize_unarmed',350000,900000,' ',0,' ',' ','none',' ','private_unarmed_speed_3,melee_damage_mitigation_2','stun_defense=5,combat_equillibrium=10,posture_change_down_defense=10,dizzy_defense=5,knockdown_defense=20,private_unarmed_combat_difficulty=100,unarmed_toughness=4',' ',' ',1,0),
 (195,'combat_unarmed_speed_04','combat_unarmed_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_unarmed_speed_03',' ','combat_meleespecialize_unarmed',450000,900000,' ',0,' ',' ','none',' ','private_unarmed_speed_4,unarmedKnockdown2','private_unarmed_combat_difficulty=125,unarmed_toughness=4',' ',' ',1,0),
 (196,'combat_unarmed_ability_01','combat_unarmed','fourByFour',0,0,0,0,6000,5,0,'combat_unarmed_novice',' ','combat_meleespecialize_unarmed',175000,500000,' ',0,' ',' ','none',' ','private_unarmed_ability_1,unarmedDizzy1','unarmed_damage=15,unarmed_speed=15,private_unarmed_combat_difficulty=125',' ',' ',1,0),
 (197,'combat_unarmed_ability_02','combat_unarmed_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_unarmed_ability_01',' ','combat_meleespecialize_unarmed',250000,700000,' ',0,' ',' ','none',' ','private_unarmed_ability_2,unarmedCombo1','unarmed_damage=15,unarmed_speed=15,private_unarmed_combat_difficulty=100',' ',' ',1,0),
 (198,'combat_unarmed_ability_03','combat_unarmed_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_unarmed_ability_02',' ','combat_meleespecialize_unarmed',350000,900000,' ',0,' ',' ','none',' ','private_unarmed_ability_3,unarmedSpinAttack2','unarmed_damage=15,unarmed_speed=15,private_unarmed_combat_difficulty=100',' ',' ',1,0),
 (199,'combat_unarmed_ability_04','combat_unarmed_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_unarmed_ability_03',' ','combat_meleespecialize_unarmed',450000,900000,' ',0,' ',' ','none',' ','private_unarmed_ability_4,unarmedCombo2','unarmed_damage=15,unarmed_speed=15,private_unarmed_combat_difficulty=125',' ',' ',1,0),
 (200,'combat_unarmed_support_01','combat_unarmed','fourByFour',0,0,0,0,6000,5,0,'combat_unarmed_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','private_unarmed_support_1,unarmedBodyHit1','melee_defense=15,ranged_defense=5,unarmed_accuracy=30,private_unarmed_combat_difficulty=125,unarmed_passive_defense=15,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (201,'combat_unarmed_support_02','combat_unarmed_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_unarmed_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ','private_unarmed_support_2,unarmedLegHit1','private_unarmed_combat_difficulty=100,melee_defense=15,ranged_defense=10,unarmed_accuracy=20,unarmed_toughness=5,unarmed_passive_defense=11,unarmed_center_of_being_efficacy=5,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (202,'combat_unarmed_support_03','combat_unarmed_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_unarmed_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','private_unarmed_support_3','melee_defense=15,ranged_defense=15,unarmed_accuracy=30,private_unarmed_combat_difficulty=100,unarmed_passive_defense=15,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=2',' ',' ',1,0),
 (203,'combat_unarmed_support_04','combat_unarmed_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_unarmed_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ','private_unarmed_support_4,unarmedHeadHit1','private_unarmed_combat_difficulty=100,melee_defense=15,ranged_defense=15,unarmed_accuracy=20,unarmed_toughness=5,unarmed_passive_defense=15,unarmed_center_of_being_efficacy=10,center_of_being_duration_unarmed=1',' ',' ',1,0),
 (204,'combat_1hsword','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (205,'combat_1hsword_novice','combat_1hsword','fourByFour',0,1,0,0,5000,6,0,'combat_brawler_1handmelee_04',' ','combat_meleespecialize_onehand',125000,350000,' ',0,' ',' ','none',' ','private_1hand_novice,melee1hHit2,cert_baton_stun','onehandmelee_accuracy=20,onehandmelee_speed=10,melee_defense=15,ranged_defense=15,dodge=15,private_onehandmelee_combat_difficulty=100,onehandmelee_toughness=4,center_of_being_duration_onehandmelee=5,onehandmelee_center_of_being_efficacy=15',' ',' ',1,0),
 (206,'combat_1hsword_master','combat_1hsword','fourByFour',0,1,0,0,10000,1,0,'combat_1hsword_accuracy_04,combat_1hsword_speed_04,combat_1hsword_ability_04,combat_1hsword_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_1hand_master,melee1hHit3,melee_damage_mitigation_3','onehandmelee_accuracy=20,onehandmelee_speed=10,alert=10,melee_defense=5,combat_equillibrium=10,dodge=15,private_onehandmelee_combat_difficulty=100,center_of_being_duration_onehandmelee=5,onehandmelee_center_of_being_efficacy=15',' ',' ',1,0),
 (207,'combat_1hsword_accuracy_01','combat_1hsword','fourByFour',0,0,0,0,6000,5,0,'combat_1hsword_novice',' ','combat_meleespecialize_onehand',175000,500000,' ',0,' ',' ','none',' ','private_1hand_accuracy_1,melee1hScatterHit1','melee_defense=12,ranged_defense=12,private_onehandmelee_combat_difficulty=125',' ',' ',1,0);
INSERT INTO `swgemu`.`skills` VALUES  (208,'combat_1hsword_accuracy_02','combat_1hsword_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_1hsword_accuracy_01',' ','combat_meleespecialize_onehand',250000,700000,' ',0,' ',' ','none',' ','private_1hand_accuracy_2','ranged_defense=15,melee_defense=15,private_onehandmelee_combat_difficulty=100',' ',' ',1,0),
 (209,'combat_1hsword_accuracy_03','combat_1hsword_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_1hsword_accuracy_02',' ','combat_meleespecialize_onehand',350000,900000,' ',0,' ',' ','none',' ','private_1hand_accuracy_3,melee1hDizzyHit2','melee_defense=12,ranged_defense=12,private_onehandmelee_combat_difficulty=100,onehandmelee_toughness=4',' ',' ',1,0),
 (210,'combat_1hsword_accuracy_04','combat_1hsword_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_1hsword_accuracy_03',' ','combat_meleespecialize_onehand',450000,900000,' ',0,' ',' ','none',' ','private_1hand_accuracy_4,melee1hScatterHit2','ranged_defense=15,melee_defense=15,private_onehandmelee_combat_difficulty=125,onehandmelee_toughness=4',' ',' ',1,0),
 (211,'combat_1hsword_speed_01','combat_1hsword','fourByFour',0,0,0,0,6000,5,0,'combat_1hsword_novice',' ','combat_meleespecialize_onehand',175000,500000,' ',0,' ',' ','none',' ','private_1hand_speed_1,melee1hHealthHit1','onehandmelee_speed=5,private_onehandmelee_combat_difficulty=125,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=5',' ',' ',1,0),
 (212,'combat_1hsword_speed_02','combat_1hsword_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_1hsword_speed_01',' ','combat_meleespecialize_onehand',250000,700000,' ',0,' ',' ','none',' ','private_1hand_speed_2','posture_change_down_defense=20,knockdown_defense=20,onehandmelee_speed=20,private_onehandmelee_combat_difficulty=100,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (213,'combat_1hsword_speed_03','combat_1hsword_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_1hsword_speed_02',' ','combat_meleespecialize_onehand',350000,900000,' ',0,' ',' ','none',' ','private_1hand_speed_3,melee1hSpinAttack2','private_onehandmelee_combat_difficulty=100,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (214,'combat_1hsword_speed_04','combat_1hsword_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_1hsword_speed_03',' ','combat_meleespecialize_onehand',450000,900000,' ',0,' ',' ','none',' ','private_1hand_speed_4,melee1hHealthHit2','posture_change_down_defense=30,knockdown_defense=30,onehandmelee_speed=20,dodge=15,private_onehandmelee_combat_difficulty=125,center_of_being_duration_onehandmelee=2,onehandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (215,'combat_1hsword_ability_01','combat_1hsword','fourByFour',0,0,0,0,6000,5,0,'combat_1hsword_novice',' ','combat_meleespecialize_onehand',175000,500000,' ',0,' ',' ','none',' ','private_1hand_ability_1,melee1hBodyHit2,melee_damage_mitigation_1','private_onehandmelee_combat_difficulty=125,dodge=15',' ',' ',1,0),
 (216,'combat_1hsword_ability_02','combat_1hsword_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_1hsword_ability_01',' ','combat_meleespecialize_onehand',250000,700000,' ',0,' ',' ','none',' ','private_1hand_ability_2','blind_defense=10,dizzy_defense=10,intimidate_defense=10,private_onehandmelee_combat_difficulty=100,dodge=15',' ',' ',1,0),
 (217,'combat_1hsword_ability_03','combat_1hsword_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_1hsword_ability_02',' ','combat_meleespecialize_onehand',350000,900000,' ',0,' ',' ','none',' ','private_1hand_ability_3,melee1hBodyHit3,melee_damage_mitigation_2','private_onehandmelee_combat_difficulty=100,dodge=15',' ',' ',1,0),
 (218,'combat_1hsword_ability_04','combat_1hsword_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_1hsword_ability_03',' ','combat_meleespecialize_onehand',450000,900000,' ',0,' ',' ','none',' ','private_1hand_ability_4','blind_defense=30,dizzy_defense=30,intimidate_defense=10,dodge=15,private_onehandmelee_combat_difficulty=125',' ',' ',1,0),
 (219,'combat_1hsword_support_01','combat_1hsword','fourByFour',0,0,0,0,6000,5,0,'combat_1hsword_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','private_1hand_support_1,melee1hBlindHit1','private_onehandmelee_combat_difficulty=125',' ',' ',1,0),
 (220,'combat_1hsword_support_02','combat_1hsword_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_1hsword_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ','private_1hand_support_2','combat_equillibrium=10,onehandmelee_accuracy=30,private_onehandmelee_combat_difficulty=100',' ',' ',1,0),
 (221,'combat_1hsword_support_03','combat_1hsword_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_1hsword_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','private_1hand_support_3,melee1hBlindHit2','private_onehandmelee_combat_difficulty=100',' ',' ',1,0),
 (222,'combat_1hsword_support_04','combat_1hsword_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_1hsword_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ','private_1hand_support_4','combat_equillibrium=10,onehandmelee_accuracy=30,private_onehandmelee_combat_difficulty=125',' ',' ',1,0),
 (223,'combat_2hsword','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (224,'combat_2hsword_novice','combat_2hsword','fourByFour',0,1,0,0,5000,6,0,'combat_brawler_2handmelee_04',' ','combat_meleespecialize_twohand',125000,350000,' ',0,' ',' ','none',' ','private_2hand_novice,melee2hHit2,cert_sword_2h_maul','twohandmelee_accuracy=15,twohandmelee_speed=10,melee_defense=5,counterattack=15,private_twohandmelee_combat_difficulty=100,twohandmelee_toughness=15,center_of_being_duration_twohandmelee=5,twohandmelee_center_of_being_efficacy=15',' ',' ',1,0),
 (225,'combat_2hsword_master','combat_2hsword','fourByFour',0,1,0,0,10000,1,0,'combat_2hsword_accuracy_04,combat_2hsword_speed_04,combat_2hsword_ability_04,combat_2hsword_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_2hand_master,melee2hHit3,melee_damage_mitigation_3','twohandmelee_accuracy=15,twohandmelee_speed=10,melee_defense=5,stun_defense=30,blind_defense=10,knockdown_defense=10,ranged_defense=5,counterattack=25,private_twohandmelee_combat_difficulty=100,center_of_being_duration_twohandmelee=5,twohandmelee_center_of_being_efficacy=15',' ',' ',1,0),
 (226,'combat_2hsword_accuracy_01','combat_2hsword','fourByFour',0,0,0,0,6000,5,0,'combat_2hsword_novice',' ','combat_meleespecialize_twohand',175000,500000,' ',0,' ',' ','none',' ','private_2hand_accuracy_1,melee2hArea1','private_twohandmelee_combat_difficulty=125',' ',' ',1,0),
 (227,'combat_2hsword_accuracy_02','combat_2hsword_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_2hsword_accuracy_01',' ','combat_meleespecialize_twohand',250000,700000,' ',0,' ',' ','none',' ','private_2hand_accuracy_2,melee2hArea2','private_twohandmelee_combat_difficulty=100',' ',' ',1,0),
 (228,'combat_2hsword_accuracy_03','combat_2hsword_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_2hsword_accuracy_02',' ','combat_meleespecialize_twohand',350000,900000,' ',0,' ',' ','none',' ','private_2hand_accuracy_3','intimidate_defense=20,dizzy_defense=20,stun_defense=20,private_twohandmelee_combat_difficulty=100,twohandmelee_toughness=4',' ',' ',1,0),
 (229,'combat_2hsword_accuracy_04','combat_2hsword_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_2hsword_accuracy_03',' ','combat_meleespecialize_twohand',450000,900000,' ',0,' ',' ','none',' ','private_2hand_accuracy_4,melee2hArea3','private_twohandmelee_combat_difficulty=125,twohandmelee_toughness=4',' ',' ',1,0),
 (230,'combat_2hsword_speed_01','combat_2hsword','fourByFour',0,0,0,0,6000,5,0,'combat_2hsword_novice',' ','combat_meleespecialize_twohand',175000,500000,' ',0,' ',' ','none',' ','private_2hand_speed_1,melee2hHeadHit2','private_twohandmelee_combat_difficulty=125',' ',' ',1,0),
 (231,'combat_2hsword_speed_02','combat_2hsword_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_2hsword_speed_01',' ','combat_meleespecialize_twohand',250000,700000,' ',0,' ',' ','none',' ','private_2hand_speed_2','twohandmelee_speed=15,private_twohandmelee_combat_difficulty=100',' ',' ',1,0),
 (232,'combat_2hsword_speed_03','combat_2hsword_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_2hsword_speed_02',' ','combat_meleespecialize_twohand',350000,900000,' ',0,' ',' ','none',' ','melee2hHeadHit3','private_twohandmelee_combat_difficulty=100',' ',' ',1,0),
 (233,'combat_2hsword_speed_04','combat_2hsword_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_2hsword_speed_03',' ','combat_meleespecialize_twohand',450000,900000,' ',0,' ',' ','none',' ',' ','twohandmelee_speed=15,private_twohandmelee_combat_difficulty=125',' ',' ',1,0),
 (234,'combat_2hsword_ability_01','combat_2hsword','fourByFour',0,0,0,0,6000,5,0,'combat_2hsword_novice',' ','combat_meleespecialize_twohand',175000,500000,' ',0,' ',' ','none',' ','melee2hSpinAttack2,melee_damage_mitigation_1','private_twohandmelee_combat_difficulty=125,counterattack=15,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (235,'combat_2hsword_ability_02','combat_2hsword_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_2hsword_ability_01',' ','combat_meleespecialize_twohand',250000,700000,' ',0,' ',' ','none',' ',' ','melee_defense=5,ranged_defense=5,posture_change_down_defense=10,private_twohandmelee_combat_difficulty=100,counterattack=15,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (236,'combat_2hsword_ability_03','combat_2hsword_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_2hsword_ability_02',' ','combat_meleespecialize_twohand',350000,900000,' ',0,' ',' ','none',' ','melee2hSweep2,melee_damage_mitigation_2','private_twohandmelee_combat_difficulty=100,counterattack=15,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (237,'combat_2hsword_ability_04','combat_2hsword_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_2hsword_ability_03',' ','combat_meleespecialize_twohand',450000,900000,' ',0,' ',' ','none',' ',' ','melee_defense=5,ranged_defense=5,knockdown_defense=15,counterattack=15,private_twohandmelee_combat_difficulty=125,center_of_being_duration_twohandmelee=2,twohandmelee_center_of_being_efficacy=10',' ',' ',1,0),
 (238,'combat_2hsword_support_01','combat_2hsword','fourByFour',0,0,0,0,6000,5,0,'combat_2hsword_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','melee2hMindHit1','private_twohandmelee_combat_difficulty=125',' ',' ',1,0),
 (239,'combat_2hsword_support_02','combat_2hsword_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_2hsword_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ',' ','twohandmelee_accuracy=20,private_twohandmelee_combat_difficulty=100',' ',' ',1,0),
 (240,'combat_2hsword_support_03','combat_2hsword_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_2hsword_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','melee2hMindHit2,cert_2h_sword_scythe','private_twohandmelee_combat_difficulty=100',' ',' ',1,0),
 (241,'combat_2hsword_support_04','combat_2hsword_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_2hsword_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ',' ','twohandmelee_accuracy=30,private_twohandmelee_combat_difficulty=125,counterattack=10',' ',' ',1,0),
 (242,'combat_polearm','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (243,'combat_polearm_novice','combat_polearm','fourByFour',0,1,0,0,5000,6,0,'combat_brawler_polearm_04',' ','combat_meleespecialize_polearm',125000,350000,' ',0,' ',' ','none',' ','private_polearm_novice,polearmHit2,cert_lance_vibrolance','polearm_accuracy=20,polearm_speed=10,melee_defense=5,block=25,private_polearm_combat_difficulty=100,polearm_toughness=10,center_of_being_duration_polearm=5,polearm_center_of_being_efficacy=15',' ',' ',1,0),
 (244,'combat_polearm_master','combat_polearm','fourByFour',0,1,0,0,10000,1,0,'combat_polearm_accuracy_04,combat_polearm_speed_04,combat_polearm_ability_04,combat_polearm_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','private_polearm_master,polearmHit3,melee_damage_mitigation_3','polearm_accuracy=20,polearm_speed=10,melee_defense=15,ranged_defense=15,posture_change_down_defense=10,dizzy_defense=20,stun_defense=30,block=30,private_polearm_combat_difficulty=100,center_of_being_duration_polearm=5,polearm_center_of_being_efficacy=15',' ',' ',1,0),
 (245,'combat_polearm_accuracy_01','combat_polearm','fourByFour',0,0,0,0,6000,5,0,'combat_polearm_novice',' ','combat_meleespecialize_polearm',175000,500000,' ',0,' ',' ','none',' ','private_polearm_accuracy_1,polearmStun2','private_polearm_combat_difficulty=125',' ',' ',1,0),
 (246,'combat_polearm_accuracy_02','combat_polearm_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_polearm_accuracy_01',' ','combat_meleespecialize_polearm',250000,700000,' ',0,' ',' ','none',' ','private_polearm_accuracy_2,cert_lance_nightsister','polearm_speed=15,private_polearm_combat_difficulty=100',' ',' ',1,0),
 (247,'combat_polearm_accuracy_03','combat_polearm_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_polearm_accuracy_02',' ','combat_meleespecialize_polearm',350000,900000,' ',0,' ',' ','none',' ','private_polearm_accuracy_3,polearmSpinAttack2','private_polearm_combat_difficulty=100',' ',' ',1,0),
 (248,'combat_polearm_accuracy_04','combat_polearm_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_polearm_accuracy_03',' ','combat_meleespecialize_polearm',450000,900000,' ',0,' ',' ','none',' ','private_polearm_accuracy_4','polearm_speed=15,private_polearm_combat_difficulty=125',' ',' ',1,0),
 (249,'combat_polearm_speed_01','combat_polearm','fourByFour',0,0,0,0,6000,5,0,'combat_polearm_novice',' ','combat_meleespecialize_polearm',175000,500000,' ',0,' ',' ','none',' ','polearmLegHit2','private_polearm_combat_difficulty=125',' ',' ',1,0),
 (250,'combat_polearm_speed_02','combat_polearm_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_polearm_speed_01',' ','combat_meleespecialize_polearm',250000,700000,' ',0,' ',' ','none',' ','polearmArea1,cert','private_polearm_combat_difficulty=100',' ',' ',1,0),
 (251,'combat_polearm_speed_03','combat_polearm_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_polearm_speed_02',' ','combat_meleespecialize_polearm',350000,900000,' ',0,' ',' ','none',' ','polearmLegHit3','private_polearm_combat_difficulty=100',' ',' ',1,0),
 (252,'combat_polearm_speed_04','combat_polearm_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_polearm_speed_03',' ','combat_meleespecialize_polearm',450000,900000,' ',0,' ',' ','none',' ','polearmArea2','private_polearm_combat_difficulty=125',' ',' ',1,0),
 (253,'combat_polearm_ability_01','combat_polearm','fourByFour',0,0,0,0,6000,5,0,'combat_polearm_novice',' ','combat_meleespecialize_polearm',175000,500000,' ',0,' ',' ','none',' ','polearmSweep1,melee_damage_mitigation_1','private_polearm_combat_difficulty=125,block=15,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (254,'combat_polearm_ability_02','combat_polearm_ability_01','fourByFour',0,0,0,0,7000,4,0,'combat_polearm_ability_01',' ','combat_meleespecialize_polearm',250000,700000,' ',0,' ',' ','none',' ',' ','melee_defense=5,ranged_defense=5,knockdown_defense=10,posture_change_down_defense=10,dizzy_defense=10,stun_defense=10,blind_defense=10,private_polearm_combat_difficulty=100,block=15,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (255,'combat_polearm_ability_03','combat_polearm_ability_02','fourByFour',0,0,0,0,8000,3,0,'combat_polearm_ability_02',' ','combat_meleespecialize_polearm',350000,900000,' ',0,' ',' ','none',' ','polearmSweep2,melee_damage_mitigation_2','private_polearm_combat_difficulty=100,block=15,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (256,'combat_polearm_ability_04','combat_polearm_ability_03','fourByFour',0,1,0,0,9000,2,0,'combat_polearm_ability_03',' ','combat_meleespecialize_polearm',450000,900000,' ',0,' ',' ','none',' ',' ','melee_defense=5,ranged_defense=5,knockdown_defense=10,posture_change_down_defense=10,dizzy_defense=10,stun_defense=10,blind_defense=10,block=15,private_polearm_combat_difficulty=125,polearm_toughness=4,center_of_being_duration_polearm=2,polearm_center_of_being_efficacy=10',' ',' ',1,0),
 (257,'combat_polearm_support_01','combat_polearm','fourByFour',0,0,0,0,6000,5,0,'combat_polearm_novice',' ','combat_general',60000,170000,' ',0,' ',' ','none',' ','polearmActionHit1','private_polearm_combat_difficulty=125,polearm_toughness=4',' ',' ',1,0),
 (258,'combat_polearm_support_02','combat_polearm_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_polearm_support_01',' ','combat_general',85000,240000,' ',0,' ',' ','none',' ',' ','polearm_accuracy=30,private_polearm_combat_difficulty=100',' ',' ',1,0),
 (259,'combat_polearm_support_03','combat_polearm_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_polearm_support_02',' ','combat_general',120000,300000,' ',0,' ',' ','none',' ','polearmActionHit2','private_polearm_combat_difficulty=100',' ',' ',1,0),
 (260,'combat_polearm_support_04','combat_polearm_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_polearm_support_03',' ','combat_general',150000,300000,' ',0,' ',' ','none',' ',' ','polearm_accuracy=30,private_polearm_combat_difficulty=125',' ',' ',1,0),
 (261,'social_dancer','social','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (262,'social_dancer_novice','social_dancer','fourByFour',0,1,0,0,5000,6,0,'social_entertainer_dance_04,social_entertainer_healing_04',' ','dance',50000,350000,' ',0,' ',' ','none',' ','startDance+popular,startDance+poplock,registerWithLocation','healing_dance_ability=10,healing_dance_wound=5,healing_dance_shock=10,healing_dance_mind=10',' ',' ',1,0),
 (263,'social_dancer_master','social_dancer','fourByFour',0,1,0,0,10000,1,0,'social_dancer_ability_04,social_dancer_wound_04,social_dancer_knowledge_04,social_dancer_shock_04',' ',' ',0,0,' ',0,' ',' ','none',' ','startDance+lyrical2,startDance+exotic3,startDance+exotic4,place_cantina,place_theater','healing_dance_ability=10,healing_dance_wound=15,healing_dance_shock=25,healing_dance_mind=25,melee_defense=7,ranged_defense=7,private_place_cantina=100,private_place_theater=100',' ',' ',1,0),
 (264,'social_dancer_ability_01','social_dancer','fourByFour',0,0,0,0,6000,5,0,'social_dancer_novice',' ','dance',87500,500000,' ',0,' ',' ','none',' ','spotlight,colorlights,dazzle','healing_dance_mind=10',' ',' ',1,0),
 (265,'social_dancer_ability_02','social_dancer_ability_01','fourByFour',0,0,0,0,7000,4,0,'social_dancer_ability_01',' ','dance',125000,700000,' ',0,' ',' ','none',' ','distract','healing_dance_mind=10',' ',' ',1,0),
 (266,'social_dancer_ability_03','social_dancer_ability_02','fourByFour',0,0,0,0,8000,3,0,'social_dancer_ability_02',' ','dance',175000,900000,' ',0,' ',' ','none',' ','smokebomb','healing_dance_mind=20',' ',' ',1,0),
 (267,'social_dancer_ability_04','social_dancer_ability_03','fourByFour',0,1,0,0,9000,2,0,'social_dancer_ability_03',' ','dance',225000,900000,' ',0,' ',' ','none',' ',' ','healing_dance_mind=25',' ',' ',1,0),
 (268,'social_dancer_wound_01','social_dancer','fourByFour',0,0,0,0,6000,5,0,'social_dancer_novice',' ','entertainer_healing',25000,200000,' ',0,' ',' ','none',' ',' ','healing_dance_wound=5',' ',' ',1,0),
 (269,'social_dancer_wound_02','social_dancer_wound_01','fourByFour',0,0,0,0,7000,4,0,'social_dancer_wound_01',' ','entertainer_healing',50000,400000,' ',0,' ',' ','none',' ',' ','healing_dance_wound=10',' ',' ',1,0),
 (270,'social_dancer_wound_03','social_dancer_wound_02','fourByFour',0,0,0,0,8000,3,0,'social_dancer_wound_02',' ','entertainer_healing',100000,500000,' ',0,' ',' ','none',' ',' ','healing_dance_wound=10',' ',' ',1,0),
 (271,'social_dancer_wound_04','social_dancer_wound_03','fourByFour',0,1,0,0,9000,2,0,'social_dancer_wound_03',' ','entertainer_healing',125000,500000,' ',0,' ',' ','none',' ',' ','healing_dance_wound=15',' ',' ',1,0),
 (272,'social_dancer_knowledge_01','social_dancer','fourByFour',0,0,0,0,6000,5,0,'social_dancer_novice',' ','dance',87500,500000,' ',0,' ',' ','none',' ','startDance+popular2,startDance+tumble','healing_dance_ability=10',' ',' ',1,0),
 (273,'social_dancer_knowledge_02','social_dancer_knowledge_01','fourByFour',0,0,0,0,7000,4,0,'social_dancer_knowledge_01',' ','dance',125000,700000,' ',0,' ',' ','none',' ','startDance+poplock2,startDance+tumble2','healing_dance_ability=10',' ',' ',1,0),
 (274,'social_dancer_knowledge_03','social_dancer_knowledge_02','fourByFour',0,0,0,0,8000,3,0,'social_dancer_knowledge_02',' ','dance',175000,900000,' ',0,' ',' ','none',' ','startDance+lyrical,startDance+breakdance','healing_dance_ability=10',' ',' ',1,0),
 (275,'social_dancer_knowledge_04','social_dancer_knowledge_03','fourByFour',0,1,0,0,9000,2,0,'social_dancer_knowledge_03',' ','dance',225000,900000,' ',0,' ',' ','none',' ','startDance+breakdance2,startDance+exotic,startDance+exotic2','healing_dance_ability=10',' ',' ',1,0),
 (276,'social_dancer_shock_01','social_dancer','fourByFour',0,0,0,0,6000,5,0,'social_dancer_novice',' ','entertainer_healing',25000,200000,' ',0,' ',' ','none',' ',' ','healing_dance_shock=10',' ',' ',1,0),
 (277,'social_dancer_shock_02','social_dancer_shock_01','fourByFour',0,0,0,0,7000,4,0,'social_dancer_shock_01',' ','entertainer_healing',50000,400000,' ',0,' ',' ','none',' ',' ','healing_dance_shock=10',' ',' ',1,0),
 (278,'social_dancer_shock_03','social_dancer_shock_02','fourByFour',0,0,0,0,8000,3,0,'social_dancer_shock_02',' ','entertainer_healing',100000,500000,' ',0,' ',' ','none',' ',' ','healing_dance_shock=20',' ',' ',1,0),
 (279,'social_dancer_shock_04','social_dancer_shock_03','fourByFour',0,1,0,0,9000,2,0,'social_dancer_shock_03',' ','entertainer_healing',125000,500000,' ',0,' ',' ','none',' ',' ','healing_dance_shock=25',' ',' ',1,0),
 (280,'social_musician','social','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (281,'social_musician_novice','social_musician','fourByFour',0,1,0,0,5000,6,0,'social_entertainer_music_04,social_entertainer_healing_04',' ','music',50000,350000,' ',0,' ',' ','none',' ','traz,registerWithLocation,startMusic+starwars4','healing_music_ability=5,healing_music_wound=5,healing_music_shock=10,healing_music_mind=10,instrument_assembly=10','craftInstrumentGroupC',' ',1,0),
 (282,'social_musician_master','social_musician','fourByFour',0,1,0,0,10000,1,0,'social_musician_ability_04,social_musician_wound_04,social_musician_knowledge_04,social_musician_shock_04',' ',' ',0,0,' ',0,' ',' ','none',' ','startMusic+virtuoso,nalargon,place_cantina,place_theater','healing_music_ability=15,healing_music_wound=15,healing_music_shock=25,healing_music_mind=25,instrument_assembly=25,ranged_defense=7,melee_defense=7,private_place_cantina=100,private_place_theater=100',' ',' ',1,0),
 (283,'social_musician_ability_01','social_musician','fourByFour',0,0,0,0,6000,5,0,'social_musician_novice',' ','music',87500,500000,' ',0,' ',' ','none',' ','spotlight,colorlights,dazzle','instrument_assembly=10,healing_music_mind=10',' ',' ',1,0),
 (284,'social_musician_ability_02','social_musician_ability_01','fourByFour',0,0,0,0,7000,4,0,'social_musician_ability_01',' ','music',125000,700000,' ',0,' ',' ','none',' ','firejet','instrument_assembly=15,healing_music_mind=10','craftInstrumentGroupD',' ',1,0),
 (285,'social_musician_ability_03','social_musician_ability_02','fourByFour',0,0,0,0,8000,3,0,'social_musician_ability_02',' ','music',175000,900000,' ',0,' ',' ','none',' ','ventriloquism','instrument_assembly=15,healing_music_mind=20','craftInstrumentGroupE',' ',1,0),
 (286,'social_musician_ability_04','social_musician_ability_03','fourByFour',0,1,0,0,9000,2,0,'social_musician_ability_03',' ','music',225000,900000,' ',0,' ',' ','none',' ',' ','instrument_assembly=25,healing_music_mind=25','craftInstrumentGroupF',' ',1,0),
 (287,'social_musician_wound_01','social_musician','fourByFour',0,0,0,0,6000,5,0,'social_musician_novice',' ','entertainer_healing',25000,200000,' ',0,' ',' ','none',' ',' ','healing_music_wound=5',' ',' ',1,0),
 (288,'social_musician_wound_02','social_musician_wound_01','fourByFour',0,0,0,0,7000,4,0,'social_musician_wound_01',' ','entertainer_healing',50000,400000,' ',0,' ',' ','none',' ',' ','healing_music_wound=10',' ',' ',1,0),
 (289,'social_musician_wound_03','social_musician_wound_02','fourByFour',0,0,0,0,8000,3,0,'social_musician_wound_02',' ','entertainer_healing',100000,500000,' ',0,' ',' ','none',' ',' ','healing_music_wound=10',' ',' ',1,0),
 (290,'social_musician_wound_04','social_musician_wound_03','fourByFour',0,1,0,0,9000,2,0,'social_musician_wound_03',' ','entertainer_healing',125000,500000,' ',0,' ',' ','none',' ',' ','healing_music_wound=15',' ',' ',1,0),
 (291,'social_musician_knowledge_01','social_musician','fourByFour',0,0,0,0,6000,5,0,'social_musician_novice',' ','music',87500,500000,' ',0,' ',' ','none',' ','startMusic+ballad','healing_music_ability=5',' ',' ',1,0),
 (292,'social_musician_knowledge_02','social_musician_knowledge_01','fourByFour',0,0,0,0,7000,4,0,'social_musician_knowledge_01',' ','music',125000,700000,' ',0,' ',' ','none',' ','bandfill,startMusic+funk','healing_music_ability=10',' ',' ',1,0),
 (293,'social_musician_knowledge_03','social_musician_knowledge_02','fourByFour',0,0,0,0,8000,3,0,'social_musician_knowledge_02',' ','music',175000,900000,' ',0,' ',' ','none',' ','startMusic+waltz,flutedroopy','healing_music_ability=10',' ',' ',1,0),
 (294,'social_musician_knowledge_04','social_musician_knowledge_03','fourByFour',0,1,0,0,9000,2,0,'social_musician_knowledge_03',' ','music',225000,900000,' ',0,' ',' ','none',' ','startMusic+jazz,omnibox','healing_music_ability=15',' ',' ',1,0),
 (295,'social_musician_shock_01','social_musician','fourByFour',0,0,0,0,6000,5,0,'social_musician_novice',' ','entertainer_healing',25000,200000,' ',0,' ',' ','none',' ',' ','healing_music_shock=10',' ',' ',1,0),
 (296,'social_musician_shock_02','social_musician_shock_01','fourByFour',0,0,0,0,7000,4,0,'social_musician_shock_01',' ','entertainer_healing',50000,400000,' ',0,' ',' ','none',' ',' ','healing_music_shock=10',' ',' ',1,0),
 (297,'social_musician_shock_03','social_musician_shock_02','fourByFour',0,0,0,0,8000,3,0,'social_musician_shock_02',' ','entertainer_healing',100000,500000,' ',0,' ',' ','none',' ',' ','healing_music_shock=20',' ',' ',1,0),
 (298,'social_musician_shock_04','social_musician_shock_03','fourByFour',0,1,0,0,9000,2,0,'social_musician_shock_03',' ','entertainer_healing',125000,500000,' ',0,' ',' ','none',' ',' ','healing_music_shock=25',' ',' ',1,0),
 (299,'science_doctor','science','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (300,'science_doctor_novice','science_doctor','fourByFour',0,1,0,0,5000,6,0,'science_medic_master',' ','medical',11250,20000,' ',0,' ',' ','none',' ','healState,registerWithLocation','healing_wound_treatment=5,healing_wound_speed=5,medicine_assembly=10,medicine_experimentation=10,healing_ability=5','craftCurePoisonGroupA,craftStimpackStateGroupA',' ',1,0),
 (301,'science_doctor_master','science_doctor','fourByFour',0,1,0,0,10000,1,0,'science_doctor_wound_speed_04,science_doctor_wound_04,science_doctor_ability_04,science_doctor_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','place_hospital','healing_wound_treatment=25,healing_wound_speed=25,healing_ability=10,private_place_hospital=100','craftMedpackGroupE,craftMedpackBGroupE,craftCureDiseaseGroupC,craftMedpackBEnhanceGroupD',' ',1,0),
 (302,'science_doctor_wound_speed_01','science_doctor','fourByFour',0,0,0,0,6000,5,0,'science_doctor_novice',' ','medical',15000,40000,' ',0,' ',' ','none',' ',' ','healing_wound_speed=15',' ',' ',1,0),
 (303,'science_doctor_wound_speed_02','science_doctor_wound_speed_01','fourByFour',0,0,0,0,7000,4,0,'science_doctor_wound_speed_01',' ','medical',30000,60000,' ',0,' ',' ','none',' ','curePoison','healing_wound_speed=15',' ',' ',1,0),
 (304,'science_doctor_wound_speed_03','science_doctor_wound_speed_02','fourByFour',0,0,0,0,8000,3,0,'science_doctor_wound_speed_02',' ','medical',45000,80000,' ',0,' ',' ','none',' ','extinguishFire','healing_wound_speed=15',' ',' ',1,0),
 (305,'science_doctor_wound_speed_04','science_doctor_wound_speed_03','fourByFour',0,1,0,0,9000,2,0,'science_doctor_wound_speed_03',' ','medical',60000,80000,' ',0,' ',' ','none',' ','cureDisease','healing_wound_speed=25',' ',' ',1,0),
 (306,'science_doctor_wound_01','science_doctor','fourByFour',0,0,0,0,6000,5,0,'science_doctor_novice',' ','medical',15000,40000,' ',0,' ',' ','none',' ',' ','healing_wound_treatment=10',' ',' ',1,0),
 (307,'science_doctor_wound_02','science_doctor_wound_01','fourByFour',0,0,0,0,7000,4,0,'science_doctor_wound_01',' ','medical',30000,60000,' ',0,' ',' ','none',' ','healEnhance','healing_wound_treatment=15',' ',' ',1,0),
 (308,'science_doctor_wound_03','science_doctor_wound_02','fourByFour',0,0,0,0,8000,3,0,'science_doctor_wound_02',' ','medical',45000,80000,' ',0,' ',' ','none',' ',' ','healing_wound_treatment=15',' ',' ',1,0),
 (309,'science_doctor_wound_04','science_doctor_wound_03','fourByFour',0,1,0,0,9000,2,0,'science_doctor_wound_03',' ','medical',60000,80000,' ',0,' ',' ','none',' ','revivePlayer','healing_wound_treatment=25',' ',' ',1,0),
 (310,'science_doctor_ability_01','science_doctor','fourByFour',0,0,0,0,6000,5,0,'science_doctor_novice',' ','medical',15000,40000,' ',0,' ',' ','none',' ',' ','healing_ability=5',' ',' ',1,0),
 (311,'science_doctor_ability_02','science_doctor_ability_01','fourByFour',0,0,0,0,7000,4,0,'science_doctor_ability_01',' ','medical',30000,60000,' ',0,' ',' ','none',' ',' ','healing_ability=10',' ',' ',1,0),
 (312,'science_doctor_ability_03','science_doctor_ability_02','fourByFour',0,0,0,0,8000,3,0,'science_doctor_ability_02',' ','medical',45000,80000,' ',0,' ',' ','none',' ',' ','healing_ability=10',' ',' ',1,0),
 (313,'science_doctor_ability_04','science_doctor_ability_03','fourByFour',0,1,0,0,9000,2,0,'science_doctor_ability_03',' ','medical',60000,80000,' ',0,' ',' ','none',' ',' ','healing_ability=10',' ',' ',1,0),
 (314,'science_doctor_support_01','science_doctor','fourByFour',0,0,0,0,6000,5,0,'science_doctor_novice',' ','crafting_medicine_general',15000,28000,' ',0,' ',' ','none',' ',' ','medicine_assembly=10,medicine_experimentation=10','craftCureDiseaseGroupA,craftMedpackEnhanceGroupA,craftStimpackStateGroupB',' ',1,0),
 (315,'science_doctor_support_02','science_doctor_support_01','fourByFour',0,0,0,0,7000,4,0,'science_doctor_support_01',' ','crafting_medicine_general',21000,36000,' ',0,' ',' ','none',' ',' ','medicine_assembly=10,medicine_experimentation=10','craftMedpackGroupC,craftCurePoisonGroupB,craftMedpackEnhanceGroupB,craftMedpackBEnhanceGroupA',' ',1,0),
 (316,'science_doctor_support_03','science_doctor_support_02','fourByFour',0,0,0,0,8000,3,0,'science_doctor_support_02',' ','crafting_medicine_general',27000,44000,' ',0,' ',' ','none',' ',' ','medicine_assembly=10,medicine_experimentation=10','craftMedicineStimpackGroupE,craftMedpackBGroupC,craftCureDiseaseGroupB,craftMedpackEnhanceGroupC,craftMedpackBEnhanceGroupB',' ',1,0),
 (317,'science_doctor_support_04','science_doctor_support_03','fourByFour',0,1,0,0,9000,2,0,'science_doctor_support_03',' ','crafting_medicine_general',33000,44000,' ',0,' ',' ','none',' ',' ','medicine_assembly=10,medicine_experimentation=10','craftMedpackGroupD,craftMedpackBGroupD,craftCurePoisonGroupC,craftMedpackEnhanceGroupD,craftMedpackBEnhanceGroupC',' ',1,0),
 (318,'outdoors_ranger','outdoors','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (319,'outdoors_ranger_novice','outdoors_ranger','fourByFour',0,1,0,0,5000,6,0,'outdoors_scout_master',' ','scout',15000,30000,' ',0,' ',' ','none',' ','areatrack,areatrack_animal','slope_move=5,camp=5,foraging=5,creature_knowledge=5,creature_harvesting=5,private_areatrack=10','craftRangerCampGroupA',' ',1,0),
 (320,'outdoors_ranger_master','outdoors_ranger','fourByFour',0,1,0,0,10000,1,0,'outdoors_ranger_movement_04,outdoors_ranger_tracking_04,outdoors_ranger_harvest_04,outdoors_ranger_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','camouflage=20,camp=5,foraging=5,creature_knowledge=10,creature_harvesting=10,trapping=10,rescue=10,ranged_defense=10,melee_defense=10','craftRangerCamoGroupMaster',' ',1,0),
 (321,'outdoors_ranger_movement_01','outdoors_ranger','fourByFour',0,0,0,0,6000,5,0,'outdoors_ranger_novice',' ','scout',20000,40000,' ',0,' ',' ','none',' ','conceal','camouflage=40','craftRangerCamoGroupA',' ',1,0),
 (322,'outdoors_ranger_movement_02','outdoors_ranger_movement_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_ranger_movement_01',' ','scout',30000,80000,' ',0,' ',' ','none',' ',' ','slope_move=20,burst_run=10','craftRangerCamoGroupB',' ',1,0),
 (323,'outdoors_ranger_movement_03','outdoors_ranger_movement_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_ranger_movement_02',' ','scout',50000,120000,' ',0,' ',' ','none',' ',' ','camouflage=40','craftRangerCamoGroupC',' ',1,0),
 (324,'outdoors_ranger_movement_04','outdoors_ranger_movement_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_ranger_movement_03',' ','scout',70000,160000,' ',0,' ',' ','none',' ',' ','slope_move=20,burst_run=10','craftRangerCamoGroupD',' ',1,0),
 (325,'outdoors_ranger_tracking_01','outdoors_ranger','fourByFour',0,0,0,0,6000,5,0,'outdoors_ranger_novice',' ','camp',20000,40000,' ',0,' ',' ','none',' ',' ','camp=10,foraging=10',' ',' ',1,0),
 (326,'outdoors_ranger_tracking_02','outdoors_ranger_tracking_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_ranger_tracking_01',' ','camp',30000,80000,' ',0,' ',' ','none',' ',' ','camp=10,foraging=10','craftRangerCampGroupB',' ',1,0),
 (327,'outdoors_ranger_tracking_03','outdoors_ranger_tracking_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_ranger_tracking_02',' ','camp',40000,120000,' ',0,' ',' ','none',' ',' ','camp=10,foraging=10',' ',' ',1,0),
 (328,'outdoors_ranger_tracking_04','outdoors_ranger_tracking_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_ranger_tracking_03',' ','camp',60000,160000,' ',0,' ',' ','none',' ',' ','camp=10,foraging=10','craftRangerCampGroupC',' ',1,0),
 (329,'outdoors_ranger_harvest_01','outdoors_ranger','fourByFour',0,0,0,0,6000,5,0,'outdoors_ranger_novice',' ','scout',20000,40000,' ',0,' ',' ','none',' ','areatrack_direction','creature_knowledge=5,creature_harvesting=5,private_areatrack=10',' ',' ',1,0),
 (330,'outdoors_ranger_harvest_02','outdoors_ranger_harvest_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_ranger_harvest_01',' ','scout',30000,80000,' ',0,' ',' ','none',' ','areatrack_npc','creature_knowledge=10,creature_harvesting=10,creature_hit_bonus=10,private_areatrack=10',' ',' ',1,0),
 (331,'outdoors_ranger_harvest_03','outdoors_ranger_harvest_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_ranger_harvest_02',' ','scout',50000,120000,' ',0,' ',' ','none',' ','areatrack_distance','creature_knowledge=10,creature_harvesting=10,private_areatrack=10',' ',' ',1,0),
 (332,'outdoors_ranger_harvest_04','outdoors_ranger_harvest_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_ranger_harvest_03',' ','scout',70000,160000,' ',0,' ',' ','none',' ','areatrack_player','creature_knowledge=10,creature_harvesting=10,creature_hit_bonus=5,private_areatrack=10',' ',' ',1,0),
 (333,'outdoors_ranger_support_01','outdoors_ranger','fourByFour',0,0,0,0,6000,5,0,'outdoors_ranger_novice',' ','trapping',20000,40000,' ',0,' ',' ','none',' ','rescue','trapping=10,rescue=10',' ',' ',1,0),
 (334,'outdoors_ranger_support_02','outdoors_ranger_support_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_ranger_support_01',' ','trapping',30000,80000,' ',0,' ',' ','none',' ','throwFlashBomb','trapping=10,rescue=10','craftRangerTrapGroupA',' ',1,0),
 (335,'outdoors_ranger_support_03','outdoors_ranger_support_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_ranger_support_02',' ','trapping',50000,120000,' ',0,' ',' ','none',' ','throwSonicPulse','trapping=10,rescue=10','craftRangerTrapGroupB',' ',1,0),
 (336,'outdoors_ranger_support_04','outdoors_ranger_support_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_ranger_support_03',' ','trapping',70000,160000,' ',0,' ',' ','none',' ',' ','trapping=10,rescue=10',' ',' ',1,0),
 (337,'outdoors_creaturehandler','outdoors','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (338,'outdoors_creaturehandler_novice','outdoors_creaturehandler','fourByFour',0,1,0,0,5000,6,0,'outdoors_scout_movement_04,outdoors_scout_harvest_04',' ','scout',17500,25000,' ',0,' ',' ','none',' ','pet_follow,pet_release,pet_attack,tame','stored_pets=4,keep_creature=1,tame_non_aggro=5,tame_level=12',' ',' ',1,0),
 (339,'outdoors_creaturehandler_master','outdoors_creaturehandler','fourByFour',0,1,0,0,10000,1,0,'outdoors_creaturehandler_taming_04,outdoors_creaturehandler_training_04,outdoors_creaturehandler_healing_04,outdoors_creaturehandler_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','pet_transfer,pet_rangedattack','keep_creature=1,tame_non_aggro=5,tame_aggro=15,private_creature_empathy=10,private_creature_training=10,private_creature_management=10,tame_level=10,stored_pets=4',' ',' ',1,0),
 (340,'outdoors_creaturehandler_taming_01','outdoors_creaturehandler','fourByFour',0,0,0,0,6000,5,0,'outdoors_creaturehandler_novice',' ','creaturehandler',17500,60000,' ',0,' ',' ','none',' ',' ','tame_non_aggro=5,tame_level=2',' ',' ',1,0),
 (341,'outdoors_creaturehandler_taming_02','outdoors_creaturehandler_taming_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_creaturehandler_taming_01',' ','creaturehandler',52500,100000,' ',0,' ',' ','none',' ',' ','tame_non_aggro=5,tame_aggro=10,tame_level=2',' ',' ',1,0),
 (342,'outdoors_creaturehandler_taming_03','outdoors_creaturehandler_taming_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_creaturehandler_taming_02',' ','creaturehandler',87500,160000,' ',0,' ',' ','none',' ','pet_specialattack1','tame_non_aggro=5,tame_aggro=10,tame_level=3',' ',' ',1,0),
 (343,'outdoors_creaturehandler_taming_04','outdoors_creaturehandler_taming_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_creaturehandler_taming_03',' ','creaturehandler',140000,160000,' ',0,' ',' ','none',' ','pet_specialattack2','tame_non_aggro=5,tame_aggro=15,tame_level=5',' ',' ',1,0),
 (344,'outdoors_creaturehandler_training_01','outdoors_creaturehandler','fourByFour',0,0,0,0,6000,5,0,'outdoors_creaturehandler_novice',' ','creaturehandler',17500,60000,' ',0,' ',' ','none',' ','pet_stay','private_creature_training=10,tame_level=2,stored_pets=2,tame_non_aggro=5',' ',' ',1,0),
 (345,'outdoors_creaturehandler_training_02','outdoors_creaturehandler_training_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_creaturehandler_training_01',' ','creaturehandler',52500,100000,' ',0,' ',' ','none',' ','pet_guard','stored_pets=3,private_creature_training=10,tame_level=2,tame_non_aggro=5',' ',' ',1,0),
 (346,'outdoors_creaturehandler_training_03','outdoors_creaturehandler_training_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_creaturehandler_training_02',' ','creaturehandler',87500,160000,' ',0,' ',' ','none',' ','pet_patrol','private_creature_training=10,tame_level=3,stored_pets=3,tame_non_aggro=5',' ',' ',1,0),
 (347,'outdoors_creaturehandler_training_04','outdoors_creaturehandler_training_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_creaturehandler_training_03',' ','creaturehandler',140000,160000,' ',0,' ',' ','none',' ','pet_formation','stored_pets=4,private_creature_training=10,tame_level=5,tame_non_aggro=5',' ',' ',1,0),
 (348,'outdoors_creaturehandler_healing_01','outdoors_creaturehandler','fourByFour',0,0,0,0,6000,5,0,'outdoors_creaturehandler_novice',' ','creaturehandler',17500,60000,' ',0,' ',' ','none',' ','trick1','private_creature_empathy=10,tame_level=2,tame_non_aggro=5',' ',' ',1,0),
 (349,'outdoors_creaturehandler_healing_02','outdoors_creaturehandler_healing_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_creaturehandler_healing_01',' ','creaturehandler',52500,100000,' ',0,' ',' ','none',' ','emboldenpets','private_creature_empathy=10,tame_level=2,tame_non_aggro=5',' ',' ',1,0),
 (350,'outdoors_creaturehandler_healing_03','outdoors_creaturehandler_healing_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_creaturehandler_healing_02',' ','creaturehandler',87500,160000,' ',0,' ',' ','none',' ','trick2','private_creature_empathy=10,tame_level=3,tame_non_aggro=5',' ',' ',1,0),
 (351,'outdoors_creaturehandler_healing_04','outdoors_creaturehandler_healing_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_creaturehandler_healing_03',' ','creaturehandler',140000,160000,' ',0,' ',' ','none',' ','enragepets','private_creature_empathy=10,tame_level=5,tame_non_aggro=5',' ',' ',1,0),
 (352,'outdoors_creaturehandler_support_01','outdoors_creaturehandler','fourByFour',0,0,0,0,6000,5,0,'outdoors_creaturehandler_novice',' ','creaturehandler',17500,60000,' ',0,' ',' ','none',' ','pet_group','private_creature_management=10,tame_level=2,tame_non_aggro=5',' ',' ',1,0),
 (353,'outdoors_creaturehandler_support_02','outdoors_creaturehandler_support_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_creaturehandler_support_01',' ','creaturehandler',52500,100000,' ',0,' ',' ','none',' ','pet_followother','private_creature_management=10,tame_level=2,tame_non_aggro=5',' ',' ',1,0),
 (354,'outdoors_creaturehandler_support_03','outdoors_creaturehandler_support_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_creaturehandler_support_02',' ','creaturehandler',87500,160000,' ',0,' ',' ','none',' ','pet_friend','keep_creature=1,private_creature_management=10,tame_level=3,tame_non_aggro=5',' ',' ',1,0),
 (355,'outdoors_creaturehandler_support_04','outdoors_creaturehandler_support_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_creaturehandler_support_03',' ','creaturehandler',140000,160000,' ',0,' ',' ','none',' ','train_mount','private_creature_management=10,tame_level=5,tame_non_aggro=5',' ',' ',1,0),
 (356,'outdoors_bio_engineer','outdoors','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (357,'outdoors_bio_engineer_novice','outdoors_bio_engineer','fourByFour',0,1,0,0,5000,6,0,'outdoors_scout_harvest_04,science_medic_crafting_04',' ','crafting_medicine_general',10000,40000,' ',0,' ',' ','none',' ','sampleDNA','bio_engineer_assembly=10,bio_engineer_experimentation=10,dna_harvesting=15','craftBasicTissueGroup,craftBasicCreatureGroup',' ',1,0),
 (358,'outdoors_bio_engineer_master','outdoors_bio_engineer','fourByFour',0,1,0,0,10000,1,0,'outdoors_bio_engineer_creature_04,outdoors_bio_engineer_tissue_04,outdoors_bio_engineer_dna_harvesting_04,outdoors_bio_engineer_production_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','bio_engineer_assembly=25,bio_engineer_experimentation=25,dna_harvesting=25','craftAdvancedTissueGroup,craftAdvancedCreatureGroup',' ',1,0),
 (359,'outdoors_bio_engineer_creature_01','outdoors_bio_engineer','fourByFour',0,0,0,0,6000,5,0,'outdoors_bio_engineer_novice',' ','crafting_bio_engineer_creature',10000,60000,' ',0,' ',' ','none',' ',' ',' ','craftDomesticCreatureGroupA',' ',1,0),
 (360,'outdoors_bio_engineer_creature_02','outdoors_bio_engineer_creature_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_bio_engineer_creature_01',' ','crafting_bio_engineer_creature',30000,100000,' ',0,' ',' ','none',' ',' ',' ','craftAggressiveCreatureGroupA',' ',1,0),
 (361,'outdoors_bio_engineer_creature_03','outdoors_bio_engineer_creature_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_bio_engineer_creature_02',' ','crafting_bio_engineer_creature',50000,160000,' ',0,' ',' ','none',' ',' ',' ','craftDomesticCreatureGroupB',' ',1,0),
 (362,'outdoors_bio_engineer_creature_04','outdoors_bio_engineer_creature_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_bio_engineer_creature_03',' ','crafting_bio_engineer_creature',80000,160000,' ',0,' ',' ','none',' ',' ',' ','craftAggressiveCreatureGroupB',' ',1,0),
 (363,'outdoors_bio_engineer_tissue_01','outdoors_bio_engineer','fourByFour',0,0,0,0,6000,5,0,'outdoors_bio_engineer_novice',' ','crafting_bio_engineer_creature',10000,60000,' ',0,' ',' ','none',' ',' ',' ','craftTissueGroupA',' ',1,0),
 (364,'outdoors_bio_engineer_tissue_02','outdoors_bio_engineer_tissue_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_bio_engineer_tissue_01',' ','crafting_bio_engineer_creature',30000,100000,' ',0,' ',' ','none',' ',' ',' ','craftTissueGroupB',' ',1,0),
 (365,'outdoors_bio_engineer_tissue_03','outdoors_bio_engineer_tissue_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_bio_engineer_tissue_02',' ','crafting_bio_engineer_creature',50000,160000,' ',0,' ',' ','none',' ',' ',' ','craftTissueGroupC',' ',1,0),
 (366,'outdoors_bio_engineer_tissue_04','outdoors_bio_engineer_tissue_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_bio_engineer_tissue_03',' ','crafting_bio_engineer_creature',80000,160000,' ',0,' ',' ','none',' ',' ',' ','craftTissueGroupD',' ',1,0),
 (367,'outdoors_bio_engineer_dna_harvesting_01','outdoors_bio_engineer','fourByFour',0,0,0,0,6000,5,0,'outdoors_bio_engineer_novice',' ','bio_engineer_dna_harvesting',10000,60000,' ',0,' ',' ','none',' ',' ','dna_harvesting=15',' ',' ',1,0),
 (368,'outdoors_bio_engineer_dna_harvesting_02','outdoors_bio_engineer_dna_harvesting_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_bio_engineer_dna_harvesting_01',' ','bio_engineer_dna_harvesting',30000,100000,' ',0,' ',' ','none',' ',' ','dna_harvesting=15',' ',' ',1,0),
 (369,'outdoors_bio_engineer_dna_harvesting_03','outdoors_bio_engineer_dna_harvesting_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_bio_engineer_dna_harvesting_02',' ','bio_engineer_dna_harvesting',50000,160000,' ',0,' ',' ','none',' ',' ','dna_harvesting=15',' ',' ',1,0),
 (370,'outdoors_bio_engineer_dna_harvesting_04','outdoors_bio_engineer_dna_harvesting_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_bio_engineer_dna_harvesting_03',' ','bio_engineer_dna_harvesting',80000,160000,' ',0,' ',' ','none',' ',' ','dna_harvesting=15',' ',' ',1,0),
 (371,'outdoors_bio_engineer_production_01','outdoors_bio_engineer','fourByFour',0,0,0,0,6000,5,0,'outdoors_bio_engineer_novice',' ','crafting_bio_engineer_creature',10000,60000,' ',0,' ',' ','none',' ',' ','bio_engineer_assembly=10,bio_engineer_experimentation=10',' ',' ',1,0),
 (372,'outdoors_bio_engineer_production_02','outdoors_bio_engineer_production_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_bio_engineer_production_01',' ','crafting_bio_engineer_creature',30000,100000,' ',0,' ',' ','none',' ',' ','bio_engineer_assembly=15,bio_engineer_experimentation=15',' ',' ',1,0),
 (373,'outdoors_bio_engineer_production_03','outdoors_bio_engineer_production_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_bio_engineer_production_02',' ','crafting_bio_engineer_creature',50000,160000,' ',0,' ',' ','none',' ',' ','bio_engineer_assembly=15,bio_engineer_experimentation=15',' ',' ',1,0),
 (374,'outdoors_bio_engineer_production_04','outdoors_bio_engineer_production_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_bio_engineer_production_03',' ','crafting_bio_engineer_creature',80000,160000,' ',0,' ',' ','none',' ',' ','bio_engineer_assembly=25,bio_engineer_experimentation=25',' ',' ',1,0),
 (375,'crafting_armorsmith','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (376,'crafting_armorsmith_novice','crafting_armorsmith','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_engineering_04',' ','crafting_general',16800,40000,' ',0,' ',' ','none',' ',' ','armor_assembly=10,armor_experimentation=10,armor_customization=20','craftArmorPersonalGroupA',' ',1,0),
 (377,'crafting_armorsmith_master','crafting_armorsmith','fourByFour',0,1,0,0,10000,1,0,'crafting_armorsmith_personal_04,crafting_armorsmith_heavy_04,crafting_armorsmith_deflectors_04,crafting_armorsmith_complexity_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','armor_assembly=25,armor_experimentation=25,armor_customization=55','craftArmorLightLayersGroupE,craftArmorPersonalGroupF',' ',1,0),
 (378,'crafting_armorsmith_personal_01','crafting_armorsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_armorsmith_novice',' ','crafting_clothing_armor',28000,56000,' ',0,' ',' ','none',' ',' ',' ','craftArmorPersonalGroupB',' ',1,0),
 (379,'crafting_armorsmith_personal_02','crafting_armorsmith_personal_01','fourByFour',0,0,0,0,7000,4,0,'crafting_armorsmith_personal_01',' ','crafting_clothing_armor',39200,72000,' ',0,' ',' ','none',' ',' ',' ','craftArmorPersonalGroupC',' ',1,0),
 (380,'crafting_armorsmith_personal_03','crafting_armorsmith_personal_02','fourByFour',0,0,0,0,8000,3,0,'crafting_armorsmith_personal_02',' ','crafting_clothing_armor',50400,100000,' ',0,' ',' ','none',' ',' ',' ','craftArmorPersonalGroupD',' ',1,0),
 (381,'crafting_armorsmith_personal_04','crafting_armorsmith_personal_03','fourByFour',0,1,0,0,9000,2,0,'crafting_armorsmith_personal_03',' ','crafting_clothing_armor',61600,120000,' ',0,' ',' ','none',' ',' ',' ','craftArmorPersonalGroupE',' ',1,0),
 (382,'crafting_armorsmith_heavy_01','crafting_armorsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_armorsmith_novice',' ','crafting_clothing_armor',28000,56000,' ',0,' ',' ','none',' ',' ',' ','craftArmorLightLayersGroupA',' ',1,0),
 (383,'crafting_armorsmith_heavy_02','crafting_armorsmith_heavy_01','fourByFour',0,0,0,0,7000,4,0,'crafting_armorsmith_heavy_01',' ','crafting_clothing_armor',39200,72000,' ',0,' ',' ','none',' ',' ',' ','craftArmorLightLayersGroupB',' ',1,0),
 (384,'crafting_armorsmith_heavy_03','crafting_armorsmith_heavy_02','fourByFour',0,0,0,0,8000,3,0,'crafting_armorsmith_heavy_02',' ','crafting_clothing_armor',50400,100000,' ',0,' ',' ','none',' ',' ',' ','craftArmorLightLayersGroupC',' ',1,0),
 (385,'crafting_armorsmith_heavy_04','crafting_armorsmith_heavy_03','fourByFour',0,1,0,0,9000,2,0,'crafting_armorsmith_heavy_03',' ','crafting_clothing_armor',61600,120000,' ',0,' ',' ','none',' ',' ',' ','craftArmorLightLayersGroupD',' ',1,0),
 (386,'crafting_armorsmith_deflectors_01','crafting_armorsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_armorsmith_novice',' ','crafting_clothing_armor',28000,56000,' ',0,' ',' ','none',' ',' ',' ','craftArmorShieldsGroupA',' ',1,0),
 (387,'crafting_armorsmith_deflectors_02','crafting_armorsmith_deflectors_01','fourByFour',0,0,0,0,7000,4,0,'crafting_armorsmith_deflectors_01',' ','crafting_clothing_armor',39200,72000,' ',0,' ',' ','none',' ',' ',' ','craftArmorShieldsGroupB',' ',1,0),
 (388,'crafting_armorsmith_deflectors_03','crafting_armorsmith_deflectors_02','fourByFour',0,0,0,0,8000,3,0,'crafting_armorsmith_deflectors_02',' ','crafting_clothing_armor',50400,100000,' ',0,' ',' ','none',' ',' ',' ','craftArmorShieldsGroupC',' ',1,0),
 (389,'crafting_armorsmith_deflectors_04','crafting_armorsmith_deflectors_03','fourByFour',0,1,0,0,9000,2,0,'crafting_armorsmith_deflectors_03',' ','crafting_clothing_armor',61600,120000,' ',0,' ',' ','none',' ',' ',' ','craftArmorShieldsGroupD',' ',1,0),
 (390,'crafting_armorsmith_complexity_01','crafting_armorsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_armorsmith_novice',' ','crafting_clothing_armor',28000,56000,' ',0,' ',' ','none',' ',' ','armor_assembly=10,armor_experimentation=10,armor_customization=20',' ',' ',1,0),
 (391,'crafting_armorsmith_complexity_02','crafting_armorsmith_complexity_01','fourByFour',0,0,0,0,7000,4,0,'crafting_armorsmith_complexity_01',' ','crafting_clothing_armor',39200,72000,' ',0,' ',' ','none',' ',' ','armor_assembly=15,armor_experimentation=15,armor_customization=20',' ',' ',1,0),
 (392,'crafting_armorsmith_complexity_03','crafting_armorsmith_complexity_02','fourByFour',0,0,0,0,8000,3,0,'crafting_armorsmith_complexity_02',' ','crafting_clothing_armor',50400,100000,' ',0,' ',' ','none',' ',' ','armor_assembly=20,armor_experimentation=20,armor_customization=20',' ',' ',1,0),
 (393,'crafting_armorsmith_complexity_04','crafting_armorsmith_complexity_03','fourByFour',0,1,0,0,9000,2,0,'crafting_armorsmith_complexity_03',' ','crafting_clothing_armor',61600,120000,' ',0,' ',' ','none',' ',' ','armor_assembly=20,armor_experimentation=20,armor_customization=20',' ',' ',1,0),
 (394,'crafting_weaponsmith','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (395,'crafting_weaponsmith_novice','crafting_weaponsmith','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_engineering_04',' ','crafting_general',21000,40000,' ',0,' ',' ','none',' ',' ','weapon_assembly=10,weapon_experimentation=10','craftWeaponMeleeGroupA,craftWeaponRangedGroupA,craftMunitionsGroupA',' ',1,0),
 (396,'crafting_weaponsmith_master','crafting_weaponsmith','fourByFour',0,1,0,0,10000,1,0,'crafting_weaponsmith_melee_04,crafting_weaponsmith_firearms_04,crafting_weaponsmith_munitions_04,crafting_weaponsmith_techniques_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','weapon_assembly=25,weapon_experimentation=25','craftWeaponRangedGroupF,craftMunitionsGroupF,craftWeaponMeleeGroupF',' ',1,0),
 (397,'crafting_weaponsmith_melee_01','crafting_weaponsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_weaponsmith_novice',' ','crafting_weapons_general',35000,56000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponMeleeGroupB',' ',1,0),
 (398,'crafting_weaponsmith_melee_02','crafting_weaponsmith_melee_01','fourByFour',0,0,0,0,7000,4,0,'crafting_weaponsmith_melee_01',' ','crafting_weapons_general',49000,72000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponMeleeGroupC',' ',1,0),
 (399,'crafting_weaponsmith_melee_03','crafting_weaponsmith_melee_02','fourByFour',0,0,0,0,8000,3,0,'crafting_weaponsmith_melee_02',' ','crafting_weapons_general',63000,100000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponMeleeGroupD',' ',1,0),
 (400,'crafting_weaponsmith_melee_04','crafting_weaponsmith_melee_03','fourByFour',0,1,0,0,9000,2,0,'crafting_weaponsmith_melee_03',' ','crafting_weapons_general',77000,120000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponMeleeGroupE',' ',1,0),
 (401,'crafting_weaponsmith_firearms_01','crafting_weaponsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_weaponsmith_novice',' ','crafting_weapons_general',35000,56000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponRangedGroupB',' ',1,0),
 (402,'crafting_weaponsmith_firearms_02','crafting_weaponsmith_firearms_01','fourByFour',0,0,0,0,7000,4,0,'crafting_weaponsmith_firearms_01',' ','crafting_weapons_general',49000,72000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponRangedGroupC',' ',1,0),
 (403,'crafting_weaponsmith_firearms_03','crafting_weaponsmith_firearms_02','fourByFour',0,0,0,0,8000,3,0,'crafting_weaponsmith_firearms_02',' ','crafting_weapons_general',63000,100000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponRangedGroupD',' ',1,0),
 (404,'crafting_weaponsmith_firearms_04','crafting_weaponsmith_firearms_03','fourByFour',0,1,0,0,9000,2,0,'crafting_weaponsmith_firearms_03',' ','crafting_weapons_general',77000,120000,' ',0,' ',' ','none',' ',' ',' ','craftWeaponRangedGroupE',' ',1,0),
 (405,'crafting_weaponsmith_munitions_01','crafting_weaponsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_weaponsmith_novice',' ','crafting_weapons_general',35000,56000,' ',0,' ',' ','none',' ',' ',' ','craftMunitionsGroupB',' ',1,0),
 (406,'crafting_weaponsmith_munitions_02','crafting_weaponsmith_munitions_01','fourByFour',0,0,0,0,7000,4,0,'crafting_weaponsmith_munitions_01',' ','crafting_weapons_general',49000,72000,' ',0,' ',' ','none',' ',' ',' ','craftMunitionsGroupC',' ',1,0),
 (407,'crafting_weaponsmith_munitions_03','crafting_weaponsmith_munitions_02','fourByFour',0,0,0,0,8000,3,0,'crafting_weaponsmith_munitions_02',' ','crafting_weapons_general',63000,100000,' ',0,' ',' ','none',' ',' ',' ','craftMunitionsGroupD',' ',1,0),
 (408,'crafting_weaponsmith_munitions_04','crafting_weaponsmith_munitions_03','fourByFour',0,1,0,0,9000,2,0,'crafting_weaponsmith_munitions_03',' ','crafting_weapons_general',77000,120000,' ',0,' ',' ','none',' ',' ',' ','craftMunitionsGroupE',' ',1,0),
 (409,'crafting_weaponsmith_techniques_01','crafting_weaponsmith','fourByFour',0,0,0,0,6000,5,0,'crafting_weaponsmith_novice',' ','crafting_weapons_general',35000,56000,' ',0,' ',' ','none',' ',' ','weapon_assembly=10,weapon_experimentation=10',' ',' ',1,0),
 (410,'crafting_weaponsmith_techniques_02','crafting_weaponsmith_techniques_01','fourByFour',0,0,0,0,7000,4,0,'crafting_weaponsmith_techniques_01',' ','crafting_weapons_general',49000,72000,' ',0,' ',' ','none',' ',' ','weapon_assembly=15,weapon_experimentation=15',' ',' ',1,0),
 (411,'crafting_weaponsmith_techniques_03','crafting_weaponsmith_techniques_02','fourByFour',0,0,0,0,8000,3,0,'crafting_weaponsmith_techniques_02',' ','crafting_weapons_general',63000,100000,' ',0,' ',' ','none',' ',' ','weapon_assembly=20,weapon_experimentation=20',' ',' ',1,0),
 (412,'crafting_weaponsmith_techniques_04','crafting_weaponsmith_techniques_03','fourByFour',0,1,0,0,9000,2,0,'crafting_weaponsmith_techniques_03',' ','crafting_weapons_general',77000,120000,' ',0,' ',' ','none',' ',' ','weapon_assembly=20,weapon_experimentation=20',' ',' ',1,0),
 (413,'crafting_chef','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (414,'crafting_chef_novice','crafting_chef','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_domestic_04',' ','crafting_general',19200,40000,' ',0,' ',' ','none',' ',' ','food_assembly=20,food_experimentation=20','craftFoodNoviceGroupA,craftFoodNoviceGroupB,craftFoodNoviceGroupC',' ',1,0),
 (415,'crafting_chef_master','crafting_chef','fourByFour',0,1,0,0,10000,1,0,'crafting_chef_drink_04,crafting_chef_dish_04,crafting_chef_dessert_04,crafting_chef_techniques_04',' ',' ',0,0,' ',0,' ',' ','none',' ','place_cantina','food_assembly=10,food_experimentation=10,private_place_cantina=100','craftFoodMaster',' ',1,0),
 (416,'crafting_chef_dish_01','crafting_chef','fourByFour',0,0,0,0,6000,5,0,'crafting_chef_novice',' ','crafting_food_general',32000,56000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDishGroupA',' ',1,0),
 (417,'crafting_chef_dish_02','crafting_chef_dish_01','fourByFour',0,0,0,0,7000,4,0,'crafting_chef_dish_01',' ','crafting_food_general',44800,72000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDishGroupB',' ',1,0),
 (418,'crafting_chef_dish_03','crafting_chef_dish_02','fourByFour',0,0,0,0,8000,3,0,'crafting_chef_dish_02',' ','crafting_food_general',57600,100000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDishGroupC',' ',1,0),
 (419,'crafting_chef_dish_04','crafting_chef_dish_03','fourByFour',0,1,0,0,9000,2,0,'crafting_chef_dish_03',' ','crafting_food_general',70400,120000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDishGroupD',' ',1,0),
 (420,'crafting_chef_dessert_01','crafting_chef','fourByFour',0,0,0,0,6000,5,0,'crafting_chef_novice',' ','crafting_food_general',32000,56000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDessertGroupA',' ',1,0),
 (421,'crafting_chef_dessert_02','crafting_chef_dessert_01','fourByFour',0,0,0,0,7000,4,0,'crafting_chef_dessert_01',' ','crafting_food_general',44800,72000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDessertGroupB',' ',1,0),
 (422,'crafting_chef_dessert_03','crafting_chef_dessert_02','fourByFour',0,0,0,0,8000,3,0,'crafting_chef_dessert_02',' ','crafting_food_general',57600,100000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDessertGroupC',' ',1,0),
 (423,'crafting_chef_dessert_04','crafting_chef_dessert_03','fourByFour',0,1,0,0,9000,2,0,'crafting_chef_dessert_03',' ','crafting_food_general',70400,120000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDessertGroupD',' ',1,0),
 (424,'crafting_chef_drink_01','crafting_chef','fourByFour',0,0,0,0,6000,5,0,'crafting_chef_novice',' ','crafting_food_general',32000,56000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDrinkGroupA',' ',1,0),
 (425,'crafting_chef_drink_02','crafting_chef_drink_01','fourByFour',0,0,0,0,7000,4,0,'crafting_chef_drink_01',' ','crafting_food_general',44800,72000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDrinkGroupB',' ',1,0),
 (426,'crafting_chef_drink_03','crafting_chef_drink_02','fourByFour',0,0,0,0,8000,3,0,'crafting_chef_drink_02',' ','crafting_food_general',57600,100000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDrinkGroupC',' ',1,0),
 (427,'crafting_chef_drink_04','crafting_chef_drink_03','fourByFour',0,1,0,0,9000,2,0,'crafting_chef_drink_03',' ','crafting_food_general',70400,120000,' ',0,' ',' ','none',' ',' ',' ','craftFoodDrinkGroupD',' ',1,0),
 (428,'crafting_chef_techniques_01','crafting_chef','fourByFour',0,0,0,0,6000,5,0,'crafting_chef_novice',' ','crafting_food_general',32000,56000,' ',0,' ',' ','none',' ',' ','food_assembly=10,food_experimentation=10',' ',' ',1,0),
 (429,'crafting_chef_techniques_02','crafting_chef_techniques_01','fourByFour',0,0,0,0,7000,4,0,'crafting_chef_techniques_01',' ','crafting_food_general',44800,72000,' ',0,' ',' ','none',' ',' ','food_assembly=20,food_experimentation=20',' ',' ',1,0),
 (430,'crafting_chef_techniques_03','crafting_chef_techniques_02','fourByFour',0,0,0,0,8000,3,0,'crafting_chef_techniques_02',' ','crafting_food_general',57600,100000,' ',0,' ',' ','none',' ',' ','food_assembly=20,food_experimentation=20',' ',' ',1,0),
 (431,'crafting_chef_techniques_04','crafting_chef_techniques_03','fourByFour',0,1,0,0,9000,2,0,'crafting_chef_techniques_03',' ','crafting_food_general',70400,120000,' ',0,' ',' ','none',' ',' ','food_assembly=20,food_experimentation=20',' ',' ',1,0),
 (432,'crafting_tailor','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (433,'crafting_tailor_novice','crafting_tailor','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_domestic_04',' ','crafting_general',19200,40000,' ',0,' ',' ','none',' ',' ','clothing_assembly=20,clothing_experimentation=20,clothing_customization=20','craftClothingNoviceGroupA,craftClothingNoviceGroupB,craftClothingNoviceGroupC',' ',1,0),
 (434,'crafting_tailor_master','crafting_tailor','fourByFour',0,1,0,0,10000,1,0,'crafting_tailor_casual_04,crafting_tailor_field_04,crafting_tailor_formal_04,crafting_tailor_production_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','clothing_assembly=10,clothing_experimentation=20,clothing_customization=55','craftClothingMaster',' ',1,0),
 (435,'crafting_tailor_casual_01','crafting_tailor','fourByFour',0,0,0,0,6000,5,0,'crafting_tailor_novice',' ','crafting_clothing_general',32000,56000,' ',0,' ',' ','none',' ',' ',' ','craftClothingCasualGroupA',' ',1,0),
 (436,'crafting_tailor_casual_02','crafting_tailor_casual_01','fourByFour',0,0,0,0,7000,4,0,'crafting_tailor_casual_01',' ','crafting_clothing_general',44800,72000,' ',0,' ',' ','none',' ',' ',' ','craftClothingCasualGroupB',' ',1,0),
 (437,'crafting_tailor_casual_03','crafting_tailor_casual_02','fourByFour',0,0,0,0,8000,3,0,'crafting_tailor_casual_02',' ','crafting_clothing_general',57600,100000,' ',0,' ',' ','none',' ',' ',' ','craftClothingCasualGroupC',' ',1,0),
 (438,'crafting_tailor_casual_04','crafting_tailor_casual_03','fourByFour',0,1,0,0,9000,2,0,'crafting_tailor_casual_03',' ','crafting_clothing_general',70400,120000,' ',0,' ',' ','none',' ',' ',' ','craftClothingCasualGroupD',' ',1,0),
 (439,'crafting_tailor_field_01','crafting_tailor','fourByFour',0,0,0,0,6000,5,0,'crafting_tailor_novice',' ','crafting_clothing_general',32000,56000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFieldGroupA',' ',1,0),
 (440,'crafting_tailor_field_02','crafting_tailor_field_01','fourByFour',0,0,0,0,7000,4,0,'crafting_tailor_field_01',' ','crafting_clothing_general',44800,72000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFieldGroupB',' ',1,0),
 (441,'crafting_tailor_field_03','crafting_tailor_field_02','fourByFour',0,0,0,0,8000,3,0,'crafting_tailor_field_02',' ','crafting_clothing_general',57600,100000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFieldGroupC',' ',1,0),
 (442,'crafting_tailor_field_04','crafting_tailor_field_03','fourByFour',0,1,0,0,9000,2,0,'crafting_tailor_field_03',' ','crafting_clothing_general',70400,120000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFieldGroupD',' ',1,0),
 (443,'crafting_tailor_formal_01','crafting_tailor','fourByFour',0,0,0,0,6000,5,0,'crafting_tailor_novice',' ','crafting_clothing_general',32000,56000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFormalGroupA',' ',1,0);
INSERT INTO `swgemu`.`skills` VALUES  (444,'crafting_tailor_formal_02','crafting_tailor_formal_01','fourByFour',0,0,0,0,7000,4,0,'crafting_tailor_formal_01',' ','crafting_clothing_general',44800,72000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFormalGroupB',' ',1,0),
 (445,'crafting_tailor_formal_03','crafting_tailor_formal_02','fourByFour',0,0,0,0,8000,3,0,'crafting_tailor_formal_02',' ','crafting_clothing_general',57600,100000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFormalGroupC',' ',1,0),
 (446,'crafting_tailor_formal_04','crafting_tailor_formal_03','fourByFour',0,1,0,0,9000,2,0,'crafting_tailor_formal_03',' ','crafting_clothing_general',70400,120000,' ',0,' ',' ','none',' ',' ',' ','craftClothingFormalGroupD',' ',1,0),
 (447,'crafting_tailor_production_01','crafting_tailor','fourByFour',0,0,0,0,6000,5,0,'crafting_tailor_novice',' ','crafting_clothing_general',32000,56000,' ',0,' ',' ','none',' ',' ','clothing_assembly=10,clothing_experimentation=15,clothing_customization=20',' ',' ',1,0),
 (448,'crafting_tailor_production_02','crafting_tailor_production_01','fourByFour',0,0,0,0,7000,4,0,'crafting_tailor_production_01',' ','crafting_clothing_general',44800,72000,' ',0,' ',' ','none',' ',' ','clothing_assembly=20,clothing_experimentation=15,clothing_customization=20',' ',' ',1,0),
 (449,'crafting_tailor_production_03','crafting_tailor_production_02','fourByFour',0,0,0,0,8000,3,0,'crafting_tailor_production_02',' ','crafting_clothing_general',57600,100000,' ',0,' ',' ','none',' ',' ','clothing_assembly=20,clothing_experimentation=15,clothing_customization=20',' ',' ',1,0),
 (450,'crafting_tailor_production_04','crafting_tailor_production_03','fourByFour',0,1,0,0,9000,2,0,'crafting_tailor_production_03',' ','crafting_clothing_general',70400,120000,' ',0,' ',' ','none',' ',' ','clothing_assembly=20,clothing_experimentation=15,clothing_customization=20',' ',' ',1,0),
 (451,'crafting_architect','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (452,'crafting_architect_novice','crafting_architect','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_engineering_04',' ','crafting_general',33000,40000,' ',0,' ',' ','none',' ',' ','structure_assembly=20,structure_experimentation=20','craftFurnitureGroupAA,craftStructureGroupAA,craftInstallationGroupAA',' ',1,0),
 (453,'crafting_architect_master','crafting_architect','fourByFour',0,1,0,0,10000,1,0,'crafting_architect_production_04,crafting_architect_techniques_04,crafting_architect_harvesting_04,crafting_architect_blueprints_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','structure_assembly=10,structure_experimentation=10','craftStructureGroupE,craftFurnitureGroupE,craftPlayerCityE',' ',1,0),
 (454,'crafting_architect_production_01','crafting_architect','fourByFour',0,0,0,0,6000,5,0,'crafting_architect_novice',' ','crafting_structure_general',55000,140000,' ',0,' ',' ','none',' ',' ','structure_assembly=10','craftFurnitureGroupA',' ',1,0),
 (455,'crafting_architect_production_02','crafting_architect_production_01','fourByFour',0,0,0,0,7000,4,0,'crafting_architect_production_01',' ','crafting_structure_general',77000,180000,' ',0,' ',' ','none',' ',' ','structure_assembly=20','craftFurnitureGroupB',' ',1,0),
 (456,'crafting_architect_production_03','crafting_architect_production_02','fourByFour',0,0,0,0,8000,3,0,'crafting_architect_production_02',' ','crafting_structure_general',99000,240000,' ',0,' ',' ','none',' ',' ','structure_assembly=20','craftFurnitureGroupC',' ',1,0),
 (457,'crafting_architect_production_04','crafting_architect_production_03','fourByFour',0,1,0,0,9000,2,0,'crafting_architect_production_03',' ','crafting_structure_general',121000,240000,' ',0,' ',' ','none',' ',' ','structure_assembly=20','craftFurnitureGroupD',' ',1,0),
 (458,'crafting_architect_techniques_01','crafting_architect','fourByFour',0,0,0,0,6000,5,0,'crafting_architect_novice',' ','crafting_structure_general',55000,140000,' ',0,' ',' ','none',' ',' ','structure_experimentation=10','craftPlayerCityA',' ',1,0),
 (459,'crafting_architect_techniques_02','crafting_architect_techniques_01','fourByFour',0,0,0,0,7000,4,0,'crafting_architect_techniques_01',' ','crafting_structure_general',77000,180000,' ',0,' ',' ','none',' ',' ','structure_experimentation=20','craftPlayerCityB',' ',1,0),
 (460,'crafting_architect_techniques_03','crafting_architect_techniques_02','fourByFour',0,0,0,0,8000,3,0,'crafting_architect_techniques_02',' ','crafting_structure_general',99000,240000,' ',0,' ',' ','none',' ',' ','structure_experimentation=20','craftPlayerCityC',' ',1,0),
 (461,'crafting_architect_techniques_04','crafting_architect_techniques_03','fourByFour',0,1,0,0,9000,2,0,'crafting_architect_techniques_03',' ','crafting_structure_general',121000,240000,' ',0,' ',' ','none',' ',' ','structure_experimentation=20','craftPlayerCityD',' ',1,0),
 (462,'crafting_architect_harvesting_01','crafting_architect','fourByFour',0,0,0,0,6000,5,0,'crafting_architect_novice',' ','crafting_structure_general',55000,140000,' ',0,' ',' ','none',' ',' ',' ','craftInstallationGroupA',' ',1,0),
 (463,'crafting_architect_harvesting_02','crafting_architect_harvesting_01','fourByFour',0,0,0,0,7000,4,0,'crafting_architect_harvesting_01',' ','crafting_structure_general',77000,180000,' ',0,' ',' ','none',' ',' ',' ','craftInstallationGroupB',' ',1,0),
 (464,'crafting_architect_harvesting_03','crafting_architect_harvesting_02','fourByFour',0,0,0,0,8000,3,0,'crafting_architect_harvesting_02',' ','crafting_structure_general',99000,240000,' ',0,' ',' ','none',' ',' ',' ','craftInstallationGroupC',' ',1,0),
 (465,'crafting_architect_harvesting_04','crafting_architect_harvesting_03','fourByFour',0,1,0,0,9000,2,0,'crafting_architect_harvesting_03',' ','crafting_structure_general',121000,240000,' ',0,' ',' ','none',' ',' ',' ','craftInstallationGroupD',' ',1,0),
 (466,'crafting_architect_blueprints_01','crafting_architect','fourByFour',0,0,0,0,6000,5,0,'crafting_architect_novice',' ','crafting_structure_general',55000,140000,' ',0,' ',' ','none',' ',' ',' ','craftStructureGroupA',' ',1,0),
 (467,'crafting_architect_blueprints_02','crafting_architect_blueprints_01','fourByFour',0,0,0,0,7000,4,0,'crafting_architect_blueprints_01',' ','crafting_structure_general',77000,180000,' ',0,' ',' ','none',' ',' ',' ','craftStructureGroupB',' ',1,0),
 (468,'crafting_architect_blueprints_03','crafting_architect_blueprints_02','fourByFour',0,0,0,0,8000,3,0,'crafting_architect_blueprints_02',' ','crafting_structure_general',99000,240000,' ',0,' ',' ','none',' ',' ',' ','craftStructureGroupC',' ',1,0),
 (469,'crafting_architect_blueprints_04','crafting_architect_blueprints_03','fourByFour',0,1,0,0,9000,2,0,'crafting_architect_blueprints_03',' ','crafting_structure_general',121000,240000,' ',0,' ',' ','none',' ',' ',' ','craftStructureGroupD',' ',1,0),
 (470,'crafting_droidengineer','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (471,'crafting_droidengineer_novice','crafting_droidengineer','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_engineering_04',' ','crafting_general',28800,40000,' ',0,' ',' ','none',' ',' ','droid_assembly=20,droid_experimentation=20,droid_customization=32','craftdroidGroupA,craftdroiddefmodGroupA,craftdroidgenmodGroupA,craftDroidRepairCompA',' ',1,0),
 (472,'crafting_droidengineer_master','crafting_droidengineer','fourByFour',0,1,0,0,10000,1,0,'crafting_droidengineer_production_04,crafting_droidengineer_techniques_04,crafting_droidengineer_refinement_04,crafting_droidengineer_blueprints_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','droid_assembly=10,droid_experimentation=10','craftdroidGroupF,craftdroidgenmodGroupF,craftdroiddefmodGroupF,craftDroidRepairCompB',' ',1,0),
 (473,'crafting_droidengineer_production_01','crafting_droidengineer','fourByFour',0,0,0,0,6000,5,0,'crafting_droidengineer_novice',' ','crafting_droid_general',48000,140000,' ',0,' ',' ','none',' ',' ',' ','craftdroidgenmodGroupB',' ',1,0),
 (474,'crafting_droidengineer_production_02','crafting_droidengineer_production_01','fourByFour',0,0,0,0,7000,4,0,'crafting_droidengineer_production_01',' ','crafting_droid_general',67200,180000,' ',0,' ',' ','none',' ',' ',' ','craftdroidgenmodGroupC',' ',1,0),
 (475,'crafting_droidengineer_production_03','crafting_droidengineer_production_02','fourByFour',0,0,0,0,8000,3,0,'crafting_droidengineer_production_02',' ','crafting_droid_general',86400,240000,' ',0,' ',' ','none',' ',' ',' ','craftdroidgenmodGroupD,craftdroidgenmodGroupDD',' ',1,0),
 (476,'crafting_droidengineer_production_04','crafting_droidengineer_production_03','fourByFour',0,1,0,0,9000,2,0,'crafting_droidengineer_production_03',' ','crafting_droid_general',105600,240000,' ',0,' ',' ','none',' ',' ',' ','craftdroidgenmodGroupE',' ',1,0),
 (477,'crafting_droidengineer_techniques_01','crafting_droidengineer','fourByFour',0,0,0,0,6000,5,0,'crafting_droidengineer_novice',' ','crafting_droid_general',48000,140000,' ',0,' ',' ','none',' ',' ',' ','craftdroiddefmodGroupB,craftDroidWoundRepairA',' ',1,0),
 (478,'crafting_droidengineer_techniques_02','crafting_droidengineer_techniques_01','fourByFour',0,0,0,0,7000,4,0,'crafting_droidengineer_techniques_01',' ','crafting_droid_general',67200,180000,' ',0,' ',' ','none',' ',' ',' ','craftdroiddefmodGroupC,craftDroidWoundRepairB',' ',1,0),
 (479,'crafting_droidengineer_techniques_03','crafting_droidengineer_techniques_02','fourByFour',0,0,0,0,8000,3,0,'crafting_droidengineer_techniques_02',' ','crafting_droid_general',86400,240000,' ',0,' ',' ','none',' ',' ',' ','craftdroiddefmodGroupD,craftDroidWoundRepairC',' ',1,0),
 (480,'crafting_droidengineer_techniques_04','crafting_droidengineer_techniques_03','fourByFour',0,1,0,0,9000,2,0,'crafting_droidengineer_techniques_03',' ','crafting_droid_general',105600,240000,' ',0,' ',' ','none',' ',' ',' ','craftdroiddefmodGroupE,craftDroidWoundRepairD',' ',1,0),
 (481,'crafting_droidengineer_refinement_01','crafting_droidengineer','fourByFour',0,0,0,0,6000,5,0,'crafting_droidengineer_novice',' ','crafting_droid_general',48000,140000,' ',0,' ',' ','none',' ',' ','droid_experimentation=10,droid_customization=8','craftDroidDamageRepairA',' ',1,0),
 (482,'crafting_droidengineer_refinement_02','crafting_droidengineer_refinement_01','fourByFour',0,0,0,0,7000,4,0,'crafting_droidengineer_refinement_01',' ','crafting_droid_general',67200,180000,' ',0,' ',' ','none',' ',' ','droid_experimentation=20,droid_customization=8','craftDroidDamageRepairB',' ',1,0),
 (483,'crafting_droidengineer_refinement_03','crafting_droidengineer_refinement_02','fourByFour',0,0,0,0,8000,3,0,'crafting_droidengineer_refinement_02',' ','crafting_droid_general',86400,240000,' ',0,' ',' ','none',' ',' ','droid_experimentation=20,droid_customization=8','craftDroidDamageRepairC',' ',1,0),
 (484,'crafting_droidengineer_refinement_04','crafting_droidengineer_refinement_03','fourByFour',0,1,0,0,9000,2,0,'crafting_droidengineer_refinement_03',' ','crafting_droid_general',105600,240000,' ',0,' ',' ','none',' ',' ','droid_experimentation=20,droid_customization=8','craftDroidDamageRepairD',' ',1,0),
 (485,'crafting_droidengineer_blueprints_01','crafting_droidengineer','fourByFour',0,0,0,0,6000,5,0,'crafting_droidengineer_novice',' ','crafting_droid_general',48000,140000,' ',0,' ',' ','none',' ',' ','droid_assembly=10','craftdroidGroupB',' ',1,0),
 (486,'crafting_droidengineer_blueprints_02','crafting_droidengineer_blueprints_01','fourByFour',0,0,0,0,7000,4,0,'crafting_droidengineer_blueprints_01',' ','crafting_droid_general',67200,180000,' ',0,' ',' ','none',' ',' ','droid_assembly=20','craftdroidGroupC',' ',1,0),
 (487,'crafting_droidengineer_blueprints_03','crafting_droidengineer_blueprints_02','fourByFour',0,0,0,0,8000,3,0,'crafting_droidengineer_blueprints_02',' ','crafting_droid_general',86400,240000,' ',0,' ',' ','none',' ',' ','droid_assembly=20','craftdroidGroupD',' ',1,0),
 (488,'crafting_droidengineer_blueprints_04','crafting_droidengineer_blueprints_03','fourByFour',0,1,0,0,9000,2,0,'crafting_droidengineer_blueprints_03',' ','crafting_droid_general',105600,240000,' ',0,' ',' ','none',' ',' ','droid_assembly=20','craftdroidGroupE',' ',1,0),
 (489,'crafting_merchant','crafting','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (490,'crafting_merchant_novice','crafting_merchant','fourByFour',0,1,0,0,5000,6,0,'crafting_artisan_business_04',' ','merchant',5000,20000,' ',0,' ',' ','none',' ',' ','manage_vendor=1,hiring=10,vendor_item_limit=500',' ',' ',1,0),
 (491,'crafting_merchant_master','crafting_merchant','fourByFour',0,1,0,0,10000,1,0,'crafting_merchant_advertising_04,crafting_merchant_sales_04,crafting_merchant_hiring_04,crafting_merchant_management_04',' ',' ',0,0,' ',0,' ',' ','none',' ','vendor_fees_1','manage_vendor=2,hiring=10,vendor_item_limit=1000',' ',' ',1,0),
 (492,'crafting_merchant_advertising_01','crafting_merchant','fourByFour',0,0,0,0,6000,5,0,'crafting_merchant_novice',' ','merchant',10000,40000,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (493,'crafting_merchant_advertising_02','crafting_merchant_advertising_01','fourByFour',0,0,0,0,7000,4,0,'crafting_merchant_advertising_01',' ','merchant',20000,60000,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (494,'crafting_merchant_advertising_03','crafting_merchant_advertising_02','fourByFour',0,0,0,0,8000,3,0,'crafting_merchant_advertising_02',' ','merchant',30000,80000,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (495,'crafting_merchant_advertising_04','crafting_merchant_advertising_03','fourByFour',0,1,0,0,9000,2,0,'crafting_merchant_advertising_03',' ','merchant',40000,80000,' ',0,' ',' ','none',' ','ad_fees_1',' ',' ',' ',1,0),
 (496,'crafting_merchant_sales_01','crafting_merchant','fourByFour',0,0,0,0,6000,5,0,'crafting_merchant_novice',' ','merchant',10000,40000,' ',0,' ',' ','none',' ','merchant_fees_1',' ',' ',' ',1,0),
 (497,'crafting_merchant_sales_02','crafting_merchant_sales_01','fourByFour',0,0,0,0,7000,4,0,'crafting_merchant_sales_01',' ','merchant',20000,60000,' ',0,' ',' ','none',' ','vendor_fees_1',' ',' ',' ',1,0),
 (498,'crafting_merchant_sales_03','crafting_merchant_sales_02','fourByFour',0,0,0,0,8000,3,0,'crafting_merchant_sales_02',' ','merchant',30000,80000,' ',0,' ',' ','none',' ','merchant_fees_1','vendor_item_limit=100',' ',' ',1,0),
 (499,'crafting_merchant_sales_04','crafting_merchant_sales_03','fourByFour',0,1,0,0,9000,2,0,'crafting_merchant_sales_03',' ','merchant',40000,80000,' ',0,' ',' ','none',' ','maintenance_fees_1,place_merchant_tent','manage_vendor=1,private_place_merchant_tent=100,vendor_item_limit=150',' ',' ',1,0),
 (500,'crafting_merchant_hiring_01','crafting_merchant','fourByFour',0,0,0,0,6000,5,0,'crafting_merchant_novice',' ','merchant',10000,40000,' ',0,' ',' ','none',' ',' ','hiring=20',' ',' ',1,0),
 (501,'crafting_merchant_hiring_02','crafting_merchant_hiring_01','fourByFour',0,0,0,0,7000,4,0,'crafting_merchant_hiring_01',' ','merchant',20000,60000,' ',0,' ',' ','none',' ',' ','hiring=10',' ',' ',1,0),
 (502,'crafting_merchant_hiring_03','crafting_merchant_hiring_02','fourByFour',0,0,0,0,8000,3,0,'crafting_merchant_hiring_02',' ','merchant',30000,80000,' ',0,' ',' ','none',' ',' ','hiring=15',' ',' ',1,0),
 (503,'crafting_merchant_hiring_04','crafting_merchant_hiring_03','fourByFour',0,1,0,0,9000,2,0,'crafting_merchant_hiring_03',' ','merchant',40000,80000,' ',0,' ',' ','none',' ',' ','hiring=15',' ',' ',1,0),
 (504,'crafting_merchant_management_01','crafting_merchant','fourByFour',0,0,0,0,6000,5,0,'crafting_merchant_novice',' ','merchant',10000,40000,' ',0,' ',' ','none',' ',' ','manage_vendor=1,shop_sign=1,vendor_item_limit=500',' ',' ',1,0),
 (505,'crafting_merchant_management_02','crafting_merchant_management_01','fourByFour',0,0,0,0,7000,4,0,'crafting_merchant_management_01',' ','merchant',20000,60000,' ',0,' ',' ','none',' ',' ','manage_vendor=1,shop_sign=1,vendor_item_limit=500',' ',' ',1,0),
 (506,'crafting_merchant_management_03','crafting_merchant_management_02','fourByFour',0,0,0,0,8000,3,0,'crafting_merchant_management_02',' ','merchant',30000,80000,' ',0,' ',' ','none',' ',' ','manage_vendor=2,shop_sign=1,vendor_item_limit=500',' ',' ',1,0),
 (507,'crafting_merchant_management_04','crafting_merchant_management_03','fourByFour',0,1,0,0,9000,2,0,'crafting_merchant_management_03',' ','merchant',40000,80000,' ',0,' ',' ','none',' ',' ','manage_vendor=2,shop_sign=1,vendor_item_limit=500',' ',' ',1,0),
 (508,'combat_smuggler','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (509,'combat_smuggler_novice','combat_smuggler','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_pistol_04,combat_brawler_unarmed_04',' ','combat_rangedspecialize_pistol',50000,200000,' ',0,' ',' ','none',' ','slice_containers','spice_assembly=20,spice_experimentation=20','craftSmugglerSpiceNovice,craftSmugglerToolsA',' ',1,0),
 (510,'combat_smuggler_master','combat_smuggler','fourByFour',0,1,0,0,10000,1,0,'combat_smuggler_underworld_04,combat_smuggler_slicing_04,combat_smuggler_combat_04,combat_smuggler_spice_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (511,'combat_smuggler_underworld_01','combat_smuggler','fourByFour',0,0,0,0,6000,5,0,'combat_smuggler_novice',' ','combat_rangedspecialize_pistol',75000,150000,' ',0,' ',' ','none',' ',' ','language_all_comprehend=100',' ',' ',1,0),
 (512,'combat_smuggler_underworld_02','combat_smuggler_underworld_01','fourByFour',0,0,0,0,7000,4,0,'combat_smuggler_underworld_01',' ','combat_rangedspecialize_pistol',100000,200000,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (513,'combat_smuggler_underworld_03','combat_smuggler_underworld_02','fourByFour',0,0,0,0,8000,3,0,'combat_smuggler_underworld_02',' ','combat_rangedspecialize_pistol',200000,400000,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (514,'combat_smuggler_underworld_04','combat_smuggler_underworld_03','fourByFour',0,1,0,0,9000,2,0,'combat_smuggler_underworld_03',' ','combat_rangedspecialize_pistol',300000,600000,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (515,'combat_smuggler_slicing_01','combat_smuggler','fourByFour',0,0,0,0,6000,5,0,'combat_smuggler_novice',' ','slicing',5000,10000,' ',0,' ',' ','none',' ','slice_terminals',' ',' ',' ',1,0),
 (516,'combat_smuggler_slicing_02','combat_smuggler_slicing_01','fourByFour',0,0,0,0,7000,4,0,'combat_smuggler_slicing_01',' ','slicing',10000,50000,' ',0,' ',' ','none',' ','slice_weaponsbasic',' ','craftSmugglerToolsB',' ',1,0),
 (517,'combat_smuggler_slicing_03','combat_smuggler_slicing_02','fourByFour',0,0,0,0,8000,3,0,'combat_smuggler_slicing_02',' ','slicing',25000,100000,' ',0,' ',' ','none',' ','slice_armor',' ',' ',' ',1,0),
 (518,'combat_smuggler_slicing_04','combat_smuggler_slicing_03','fourByFour',0,1,0,0,9000,2,0,'combat_smuggler_slicing_03',' ','slicing',50000,100000,' ',0,' ',' ','none',' ','slice_weaponsadvanced',' ','craftSmugglerToolsC',' ',1,0),
 (519,'combat_smuggler_combat_01','combat_smuggler','fourByFour',0,0,0,0,6000,5,0,'combat_smuggler_novice',' ','combat_rangedspecialize_pistol',175000,500000,' ',0,' ',' ','none',' ','feignDeath,ranged_damage_mitigation_1','feign_death=45',' ',' ',1,0),
 (520,'combat_smuggler_combat_02','combat_smuggler_combat_01','fourByFour',0,0,0,0,7000,4,0,'combat_smuggler_combat_01',' ','combat_rangedspecialize_pistol',250000,700000,' ',0,' ',' ','none',' ','panicShot','feign_death=5',' ',' ',1,0),
 (521,'combat_smuggler_combat_03','combat_smuggler_combat_02','fourByFour',0,0,0,0,8000,3,0,'combat_smuggler_combat_02',' ','combat_rangedspecialize_pistol',350000,900000,' ',0,' ',' ','none',' ','lowBlow,melee_damage_mitigation_1','feign_death=10',' ',' ',1,0),
 (522,'combat_smuggler_combat_04','combat_smuggler_combat_03','fourByFour',0,1,0,0,9000,2,0,'combat_smuggler_combat_03',' ','combat_rangedspecialize_pistol',450000,900000,' ',0,' ',' ','none',' ','lastDitch','feign_death=10',' ',' ',1,0),
 (523,'combat_smuggler_spice_01','combat_smuggler','fourByFour',0,0,0,0,6000,5,0,'combat_smuggler_novice',' ','crafting_spice',8000,24000,' ',0,' ',' ','none',' ',' ','spice_assembly=20,spice_experimentation=20','craftSmugglerSpiceA',' ',1,0),
 (524,'combat_smuggler_spice_02','combat_smuggler_spice_01','fourByFour',0,0,0,0,7000,4,0,'combat_smuggler_spice_01',' ','crafting_spice',12000,32000,' ',0,' ',' ','none',' ',' ','spice_assembly=20,spice_experimentation=20','craftSmugglerSpiceB',' ',1,0),
 (525,'combat_smuggler_spice_03','combat_smuggler_spice_02','fourByFour',0,0,0,0,8000,3,0,'combat_smuggler_spice_02',' ','crafting_spice',16000,40000,' ',0,' ',' ','none',' ',' ','spice_assembly=20,spice_experimentation=20','craftSmugglerSpiceC',' ',1,0),
 (526,'combat_smuggler_spice_04','combat_smuggler_spice_03','fourByFour',0,1,0,0,9000,2,0,'combat_smuggler_spice_03',' ','crafting_spice',20000,40000,' ',0,' ',' ','none',' ',' ','spice_assembly=20,spice_experimentation=20','craftSmugglerSpiceD',' ',1,0),
 (527,'combat_bountyhunter','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (528,'combat_bountyhunter_novice','combat_bountyhunter','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_master,outdoors_scout_movement_04',' ','combat_general',40000,0,' ',0,' ',' ','none',' ','cert_pistol_scatter,cert_rifle_lightning','bounty_mission_level=1,heavy_rifle_lightning_accuracy=20,heavy_rifle_lightning_speed=10,private_heavyweapon_combat_difficulty=1600',' ',' ',1,0),
 (529,'combat_bountyhunter_master','combat_bountyhunter','fourByFour',0,1,0,0,100000,1,0,'combat_bountyhunter_investigation_04,combat_bountyhunter_droidcontrol_04,combat_bountyhunter_droidresponse_04,combat_bountyhunter_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','sprayShot,fastBlast,fireLightningCone2,ranged_damage_mitigation_3','droid_tracks=4,droid_track_chance=10,droid_find_chance=10,droid_find_speed=10,droid_track_speed=10,ranged_defense=7,pistol_accuracy=10,carbine_accuracy=10,private_heavyweapon_combat_difficulty=100,private_carbine_difficulty=100,private_pistol_difficulty=100',' ',' ',1,0),
 (530,'combat_bountyhunter_investigation_01','combat_bountyhunter','fourByFour',0,0,0,0,10000,5,0,'combat_bountyhunter_novice',' ','bountyhunter',1000,10000,' ',0,' ',' ','none',' ','droid_find,ranged_damage_mitigation_1','droid_find_chance=70,droid_find_speed=10,bounty_mission_level=1',' ',' ',1,0),
 (531,'combat_bountyhunter_investigation_02','combat_bountyhunter_investigation_01','fourByFour',0,0,0,0,20000,4,0,'combat_bountyhunter_investigation_01',' ','bountyhunter',5000,20000,' ',0,' ',' ','none',' ',' ','droid_find_chance=50,droid_find_speed=40',' ',' ',1,0),
 (532,'combat_bountyhunter_investigation_03','combat_bountyhunter_investigation_02','fourByFour',0,0,0,0,30000,3,0,'combat_bountyhunter_investigation_02',' ','bountyhunter',10000,40000,' ',0,' ',' ','none',' ','droid_track,ranged_damage_mitigation_2','droid_tracks=4,droid_track_chance=50,droid_track_speed=40,droid_find_speed=30,bounty_mission_level=1',' ',' ',1,0),
 (533,'combat_bountyhunter_investigation_04','combat_bountyhunter_investigation_03','fourByFour',0,1,0,0,40000,2,0,'combat_bountyhunter_investigation_03',' ','bountyhunter',18000,60000,' ',0,' ',' ','none',' ',' ','droid_tracks=4,droid_track_chance=40,droid_track_speed=30',' ',' ',1,0),
 (534,'combat_bountyhunter_droidcontrol_01','combat_bountyhunter','fourByFour',0,0,0,0,6000,5,0,'combat_bountyhunter_novice',' ','combat_rangedspecialize_carbine',150000,300000,' ',0,' ',' ','none',' ','underHandShot','carbine_accuracy=10,carbine_speed=10,private_carbine_combat_difficulty=200',' ',' ',1,0),
 (535,'combat_bountyhunter_droidcontrol_02','combat_bountyhunter_droidcontrol_01','fourByFour',0,0,0,0,7000,4,0,'combat_bountyhunter_droidcontrol_01',' ','combat_rangedspecialize_carbine',250000,700000,' ',0,' ',' ','none',' ',' ','carbine_accuracy=10,carbine_speed=10,private_carbine_combat_difficulty=200',' ',' ',1,0),
 (536,'combat_bountyhunter_droidcontrol_03','combat_bountyhunter_droidcontrol_02','fourByFour',0,0,0,0,8000,3,0,'combat_bountyhunter_droidcontrol_02',' ','combat_rangedspecialize_carbine',350000,900000,' ',0,' ',' ','none',' ','knockdownFire','carbine_accuracy=20,carbine_speed=20,private_carbine_combat_difficulty=200',' ',' ',1,0),
 (537,'combat_bountyhunter_droidcontrol_04','combat_bountyhunter_droidcontrol_03','fourByFour',0,1,0,0,9000,2,0,'combat_bountyhunter_droidcontrol_03',' ','combat_rangedspecialize_carbine',450000,900000,' ',0,' ',' ','none',' ','confusionShot','carbine_accuracy=10,carbine_speed=10,private_carbine_combat_difficulty=200',' ',' ',1,0),
 (538,'combat_bountyhunter_droidresponse_01','combat_bountyhunter','fourByFour',0,0,0,0,6000,5,0,'combat_bountyhunter_novice',' ','combat_rangedspecialize_pistol',150000,300000,' ',0,' ',' ','none',' ','bleedingShot','pistol_accuracy=10,pistol_speed=10,private_pistol_combat_difficulty=200',' ',' ',1,0),
 (539,'combat_bountyhunter_droidresponse_02','combat_bountyhunter_droidresponse_01','fourByFour',0,0,0,0,7000,4,0,'combat_bountyhunter_droidresponse_01',' ','combat_rangedspecialize_pistol',250000,700000,' ',0,' ',' ','none',' ','eyeShot','pistol_accuracy=10,pistol_speed=10,private_pistol_combat_difficulty=200',' ',' ',1,0),
 (540,'combat_bountyhunter_droidresponse_03','combat_bountyhunter_droidresponse_02','fourByFour',0,0,0,0,8000,3,0,'combat_bountyhunter_droidresponse_02',' ','combat_rangedspecialize_pistol',350000,900000,' ',0,' ',' ','none',' ',' ','pistol_accuracy=20,pistol_speed=20,private_pistol_combat_difficulty=200',' ',' ',1,0),
 (541,'combat_bountyhunter_droidresponse_04','combat_bountyhunter_droidresponse_03','fourByFour',0,1,0,0,9000,2,0,'combat_bountyhunter_droidresponse_03',' ','combat_rangedspecialize_pistol',450000,900000,' ',0,' ',' ','none',' ','torsoShot','pistol_accuracy=10,pistol_speed=10,private_pistol_combat_difficulty=200',' ',' ',1,0),
 (542,'combat_bountyhunter_support_01','combat_bountyhunter','fourByFour',0,0,0,0,6000,5,0,'combat_bountyhunter_novice',' ','combat_rangedspecialize_heavy',150000,300000,' ',0,' ',' ','none',' ','fireLightningSingle1','heavy_rifle_lightning_speed=10,heavy_rifle_lightning_accuracy=10,private_heavyweapon_combat_difficulty=200',' ',' ',1,0),
 (543,'combat_bountyhunter_support_02','combat_bountyhunter_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_bountyhunter_support_01',' ','combat_rangedspecialize_heavy',250000,700000,' ',0,' ',' ','none',' ','fireLightningCone1','heavy_rifle_lightning_speed=10,heavy_rifle_lightning_accuracy=10,private_heavyweapon_combat_difficulty=200',' ',' ',1,0),
 (544,'combat_bountyhunter_support_03','combat_bountyhunter_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_bountyhunter_support_02',' ','combat_rangedspecialize_heavy',350000,900000,' ',0,' ',' ','none',' ',' ','heavy_rifle_lightning_speed=20,heavy_rifle_lightning_accuracy=20,private_heavyweapon_combat_difficulty=200',' ',' ',1,0),
 (545,'combat_bountyhunter_support_04','combat_bountyhunter_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_bountyhunter_support_03',' ','combat_rangedspecialize_heavy',450000,900000,' ',0,' ',' ','none',' ','fireLightningSingle2','heavy_rifle_lightning_speed=10,heavy_rifle_lightning_accuracy=10,private_heavyweapon_combat_difficulty=200',' ',' ',1,0),
 (546,'combat_commando','combat','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (547,'combat_commando_novice','combat_commando','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_master,combat_brawler_unarmed_04',' ','combat_general',40000,1500,' ',0,' ',' ','none',' ','cert_rocket_launcher,cert_pistol_launcher,cert_rifle_flame_thrower,cert_rifle_acid_beam,cert_grenade_fragmentation,throwgrenadefragmentation','heavy_flame_thrower_accuracy=10,heavy_rifle_acid_accuracy=10,private_heavyweapon_combat_difficulty=1700,thrown_accuracy=15',' ',' ',1,0),
 (548,'combat_commando_master','combat_commando','fourByFour',0,1,0,0,10000,1,0,'combat_commando_heavyweapon_accuracy_04,combat_commando_heavyweapon_speed_04,combat_commando_thrownweapon_04,combat_commando_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','cert_grenade_proton,throwgrenadeproton,flameCone2,fireAcidCone2,ranged_damage_mitigation_3','heavy_rocket_launcher_accuracy=40,thrown_accuracy=40,heavy_flame_thrower_accuracy=30,heavy_rifle_acid_accuracy=30,melee_defense=25,ranged_defense=25',' ',' ',1,0),
 (549,'combat_commando_heavyweapon_accuracy_01','combat_commando','fourByFour',0,0,0,0,6000,5,0,'combat_commando_novice',' ','combat_general',50000,20000,' ',0,' ',' ','none',' ','cert_grenade_cryoban,throwgrenadecryoban,ranged_damage_mitigation_1','thrown_accuracy=10,thrown_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (550,'combat_commando_heavyweapon_accuracy_02','combat_commando_heavyweapon_accuracy_01','fourByFour',0,0,0,0,7000,4,0,'combat_commando_heavyweapon_accuracy_01',' ','combat_general',80000,170000,' ',0,' ',' ','none',' ','cert_grenade_glop,throwgrenadeglop','thrown_speed=10,knockdown_defense=5',' ',' ',1,0),
 (551,'combat_commando_heavyweapon_accuracy_03','combat_commando_heavyweapon_accuracy_02','fourByFour',0,0,0,0,8000,3,0,'combat_commando_heavyweapon_accuracy_02',' ','combat_general',100000,240000,' ',0,' ',' ','none',' ','cert_grenade_imperial_detonator,throwimperialdetonator,ranged_damage_mitigation_2','thrown_accuracy=10,thrown_speed=10,ranged_defense=5',' ',' ',1,0),
 (552,'combat_commando_heavyweapon_accuracy_04','combat_commando_heavyweapon_accuracy_03','fourByFour',0,1,0,0,9000,2,0,'combat_commando_heavyweapon_accuracy_03',' ','combat_general',130000,300000,' ',0,' ',' ','none',' ','cert_grenade_thermal_detonator,throwthermaldetonator','thrown_accuracy=10,thrown_speed=10,melee_defense=5',' ',' ',1,0),
 (553,'combat_commando_heavyweapon_speed_01','combat_commando','fourByFour',0,0,0,0,6000,5,0,'combat_commando_novice',' ','combat_rangedspecialize_heavy',100000,300000,' ',0,' ',' ','none',' ','cert_heavy_particle_beam','heavy_rocket_launcher_accuracy=20,heavy_rocket_launcher_speed=20heavy_particle_beam_accuracy=10,heavy_particle_beam_speed=10',' ',' ',1,0),
 (554,'combat_commando_heavyweapon_speed_02','combat_commando_heavyweapon_speed_01','fourByFour',0,0,0,0,7000,4,0,'combat_commando_heavyweapon_speed_01',' ','combat_rangedspecialize_heavy',200000,400000,' ',0,' ',' ','none',' ','cert_heavy_acid_beam','heavy_rocket_launcher_accuracy=20,heavy_rocket_launcher_speed=20,heavy_particle_beam_accuracy=20,heavy_particle_beam_speed=20,heavy_acid_beam_speed=10,heavy_acid_beam_accuracy=10',' ',' ',1,0),
 (555,'combat_commando_heavyweapon_speed_03','combat_commando_heavyweapon_speed_02','fourByFour',0,0,0,0,8000,3,0,'combat_commando_heavyweapon_speed_02',' ','combat_rangedspecialize_heavy',300000,500000,' ',0,' ',' ','none',' ','cert_heavy_lightning_beam','heavy_lightning_beam_speed=10,heavy_lightning_beam_accuracy=10,heavy_rocket_launcher_accuracy=20,heavy_rocket_launcher_speed=20,heavy_particle_beam_accuracy=20,heavy_particle_beam_speed=20,heavy_acid_beam_speed=20,heavy_acid_beam_accuracy=20',' ',' ',1,0),
 (556,'combat_commando_heavyweapon_speed_04','combat_commando_heavyweapon_speed_03','fourByFour',0,1,0,0,9000,2,0,'combat_commando_heavyweapon_speed_03',' ','combat_rangedspecialize_heavy',400000,600000,' ',0,' ',' ','none',' ',' ','heavy_lightning_beam_speed=30,heavy_lightning_beam_accuracy=30,heavy_particle_beam_accuracy=20,heavy_particle_beam_speed=20,heavy_acid_beam_speed=20,heavy_acid_beam_accuracy=20',' ',' ',1,0),
 (557,'combat_commando_thrownweapon_01','combat_commando','fourByFour',0,0,0,0,6000,5,0,'combat_commando_novice',' ','combat_rangedspecialize_heavy',150000,300000,' ',0,' ',' ','none',' ','flameSingle1','heavy_flame_thrower_accuracy=15,heavy_flame_thrower_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (558,'combat_commando_thrownweapon_02','combat_commando_thrownweapon_01','fourByFour',0,0,0,0,7000,4,0,'combat_commando_thrownweapon_01',' ','combat_rangedspecialize_heavy',250000,700000,' ',0,' ',' ','none',' ','flameCone1','heavy_flame_thrower_accuracy=15,heavy_flame_thrower_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (559,'combat_commando_thrownweapon_03','combat_commando_thrownweapon_02','fourByFour',0,0,0,0,8000,3,0,'combat_commando_thrownweapon_02',' ','combat_rangedspecialize_heavy',350000,900000,' ',0,' ',' ','none',' ',' ','heavy_flame_thrower_accuracy=25,heavy_flame_thrower_speed=15,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (560,'combat_commando_thrownweapon_04','combat_commando_thrownweapon_03','fourByFour',0,1,0,0,9000,2,0,'combat_commando_thrownweapon_03',' ','combat_rangedspecialize_heavy',450000,900000,' ',0,' ',' ','none',' ','flameSingle2','heavy_flame_thrower_accuracy=15,heavy_flame_thrower_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (561,'combat_commando_support_01','combat_commando','fourByFour',0,0,0,0,6000,5,0,'combat_commando_novice',' ','combat_rangedspecialize_heavy',175000,500000,' ',0,' ',' ','none',' ','fireAcidSingle1','heavy_rifle_acid_accuracy=15,heavy_rifle_acid_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (562,'combat_commando_support_02','combat_commando_support_01','fourByFour',0,0,0,0,7000,4,0,'combat_commando_support_01',' ','combat_rangedspecialize_heavy',250000,700000,' ',0,' ',' ','none',' ','fireAcidCone1','heavy_rifle_acid_accuracy=15,heavy_rifle_acid_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (563,'combat_commando_support_03','combat_commando_support_02','fourByFour',0,0,0,0,8000,3,0,'combat_commando_support_02',' ','combat_rangedspecialize_heavy',350000,900000,' ',0,' ',' ','none',' ',' ','heavy_rifle_acid_accuracy=25,heavy_rifle_acid_speed=15,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (564,'combat_commando_support_04','combat_commando_support_03','fourByFour',0,1,0,0,9000,2,0,'combat_commando_support_03',' ','combat_rangedspecialize_heavy',450000,900000,' ',0,' ',' ','none',' ','fireAcidSingle2','heavy_rifle_acid_accuracy=15,heavy_rifle_acid_speed=10,private_heavyweapon_combat_difficulty=100',' ',' ',1,0),
 (565,'science_combatmedic','science','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (566,'science_combatmedic_novice','science_combatmedic','fourByFour',0,1,0,0,5000,6,0,'combat_marksman_support_04,science_medic_master',' ','medical',12500,20000,' ',0,' ',' ','none',' ','applyPoison','healing_range=5,healing_range_speed=5,combat_medicine_assembly=20,combat_medicine_experimentation=20,combat_healing_ability=5,combat_medic_effectiveness=5','craftStimpackRangeGroupA,craftApplyPoisonGroupA,craftMedicineComponentGroupC',' ',1,0),
 (567,'science_combatmedic_master','science_combatmedic','fourByFour',0,1,0,0,10000,1,0,'science_combatmedic_healing_range_04,science_combatmedic_healing_range_speed_04,science_combatmedic_medicine_04,science_combatmedic_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ','place_hospital','healing_range=25,healing_range_speed=25,slope_move=10,combat_healing_ability=25,combat_medic_effectiveness=25,private_place_hospital=100','craftApplyPoisonAreaGroupC,craftApplyDiseaseGroupC,craftApplyDiseaseAreaGroupC',' ',1,0),
 (568,'science_combatmedic_healing_range_01','science_combatmedic','fourByFour',0,0,0,0,6000,5,0,'science_combatmedic_novice',' ','medical',12500,40000,' ',0,' ',' ','none',' ',' ','healing_range=15,combat_medic_effectiveness=15',' ',' ',1,0),
 (569,'science_combatmedic_healing_range_02','science_combatmedic_healing_range_01','fourByFour',0,0,0,0,7000,4,0,'science_combatmedic_healing_range_01',' ','medical',25000,60000,' ',0,' ',' ','none',' ','applyDisease','healing_range=15,combat_medic_effectiveness=15',' ',' ',1,0),
 (570,'science_combatmedic_healing_range_03','science_combatmedic_healing_range_02','fourByFour',0,0,0,0,8000,3,0,'science_combatmedic_healing_range_02',' ','medical',37500,80000,' ',0,' ',' ','none',' ',' ','healing_range=15,combat_medic_effectiveness=15',' ',' ',1,0),
 (571,'science_combatmedic_healing_range_04','science_combatmedic_healing_range_03','fourByFour',0,1,0,0,9000,2,0,'science_combatmedic_healing_range_03',' ','medical',50000,80000,' ',0,' ',' ','none',' ',' ','healing_range=25,combat_medic_effectiveness=25',' ',' ',1,0),
 (572,'science_combatmedic_healing_range_speed_01','science_combatmedic','fourByFour',0,0,0,0,6000,5,0,'science_combatmedic_novice',' ','medical',12500,40000,' ',0,' ',' ','none',' ',' ','healing_range_speed=15',' ',' ',1,0),
 (573,'science_combatmedic_healing_range_speed_02','science_combatmedic_healing_range_speed_01','fourByFour',0,0,0,0,7000,4,0,'science_combatmedic_healing_range_speed_01',' ','medical',25000,60000,' ',0,' ',' ','none',' ',' ','healing_range_speed=15',' ',' ',1,0),
 (574,'science_combatmedic_healing_range_speed_03','science_combatmedic_healing_range_speed_02','fourByFour',0,0,0,0,8000,3,0,'science_combatmedic_healing_range_speed_02',' ','medical',37500,80000,' ',0,' ',' ','none',' ',' ','healing_range_speed=15',' ',' ',1,0),
 (575,'science_combatmedic_healing_range_speed_04','science_combatmedic_healing_range_speed_03','fourByFour',0,1,0,0,9000,2,0,'science_combatmedic_healing_range_speed_03',' ','medical',50000,80000,' ',0,' ',' ','none',' ','healMind','healing_range_speed=25',' ',' ',1,0),
 (576,'science_combatmedic_medicine_01','science_combatmedic','fourByFour',0,0,0,0,6000,5,0,'science_combatmedic_novice',' ','crafting_medicine_general',12500,28000,' ',0,' ',' ','none',' ',' ','combat_medicine_assembly=20,combat_medicine_experimentation=20','craftStimpackRangeGroupB,craftApplyPoisonAreaGroupA,craftApplyDiseaseGroupA',' ',1,0),
 (577,'science_combatmedic_medicine_02','science_combatmedic_medicine_01','fourByFour',0,0,0,0,7000,4,0,'science_combatmedic_medicine_01',' ','crafting_medicine_general',17500,36000,' ',0,' ',' ','none',' ',' ','combat_medicine_assembly=20,combat_medicine_experimentation=20','craftStimpackRangeGroupC,craftApplyPoisonGroupB,craftApplyDiseaseAreaGroupA,craftMedicineComponentGroupE',' ',1,0),
 (578,'science_combatmedic_medicine_03','science_combatmedic_medicine_02','fourByFour',0,0,0,0,8000,3,0,'science_combatmedic_medicine_02',' ','crafting_medicine_general',22500,44000,' ',0,' ',' ','none',' ',' ','combat_medicine_assembly=20,combat_medicine_experimentation=20','craftStimpackRangeGroupD,craftApplyPoisonAreaGroupB,craftApplyDiseaseGroupB',' ',1,0),
 (579,'science_combatmedic_medicine_04','science_combatmedic_medicine_03','fourByFour',0,1,0,0,9000,2,0,'science_combatmedic_medicine_03',' ','crafting_medicine_general',27500,44000,' ',0,' ',' ','none',' ',' ','combat_medicine_assembly=20,combat_medicine_experimentation=20','craftStimpackRangeGroupE,craftApplyPoisonGroupC,craftApplyDiseaseAreaGroupB',' ',1,0),
 (580,'science_combatmedic_support_01','science_combatmedic','fourByFour',0,0,0,0,6000,5,0,'science_combatmedic_novice',' ','medical',12500,40000,' ',0,' ',' ','none',' ',' ','combat_healing_ability=15,slope_move=10',' ',' ',1,0),
 (581,'science_combatmedic_support_02','science_combatmedic_support_01','fourByFour',0,0,0,0,7000,4,0,'science_combatmedic_support_01',' ','medical',25000,60000,' ',0,' ',' ','none',' ',' ','combat_healing_ability=15,slope_move=10',' ',' ',1,0),
 (582,'science_combatmedic_support_03','science_combatmedic_support_02','fourByFour',0,0,0,0,8000,3,0,'science_combatmedic_support_02',' ','medical',37500,80000,' ',0,' ',' ','none',' ',' ','combat_healing_ability=15,slope_move=10',' ',' ',1,0),
 (583,'science_combatmedic_support_04','science_combatmedic_support_03','fourByFour',0,1,0,0,9000,2,0,'science_combatmedic_support_03',' ','medical',50000,80000,' ',0,' ',' ','none',' ',' ','combat_healing_ability=25,slope_move=10,burst_run=10',' ',' ',1,0),
 (584,'social_imagedesigner','social','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (585,'social_imagedesigner_novice','social_imagedesigner','fourByFour',0,1,0,0,5000,6,0,'social_entertainer_hairstyle_04',' ','imagedesigner',10000,20000,' ',0,' ',' ','none',' ',' ','hair=1,body=1,face=1',' ',' ',1,0),
 (586,'social_imagedesigner_master','social_imagedesigner','fourByFour',0,1,0,0,10000,1,0,'social_imagedesigner_hairstyle_04,social_imagedesigner_exotic_04,social_imagedesigner_bodyform_04,social_imagedesigner_markings_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','markings=2,body=2,face=2',' ',' ',1,0),
 (587,'social_imagedesigner_hairstyle_01','social_imagedesigner','fourByFour',0,0,0,0,6000,4,0,'social_imagedesigner_novice',' ','imagedesigner',10000,40000,' ',0,' ',' ','none',' ',' ','hair=1',' ',' ',1,0),
 (588,'social_imagedesigner_hairstyle_02','social_imagedesigner_hairstyle_01','fourByFour',0,0,0,0,7000,3,0,'social_imagedesigner_hairstyle_01',' ','imagedesigner',20000,60000,' ',0,' ',' ','none',' ',' ','hair=2',' ',' ',1,0),
 (589,'social_imagedesigner_hairstyle_03','social_imagedesigner_hairstyle_02','fourByFour',0,0,0,0,8000,2,0,'social_imagedesigner_hairstyle_02',' ','imagedesigner',30000,80000,' ',0,' ',' ','none',' ',' ','hair=2',' ',' ',1,0),
 (590,'social_imagedesigner_hairstyle_04','social_imagedesigner_hairstyle_03','fourByFour',0,1,0,0,9000,1,0,'social_imagedesigner_hairstyle_03',' ','imagedesigner',40000,80000,' ',0,' ',' ','none',' ',' ','hair=2',' ',' ',1,0),
 (591,'social_imagedesigner_exotic_01','social_imagedesigner','fourByFour',0,0,0,0,6000,4,0,'social_imagedesigner_novice',' ','imagedesigner',10000,40000,' ',0,' ',' ','none',' ',' ','face=1',' ',' ',1,0),
 (592,'social_imagedesigner_exotic_02','social_imagedesigner_exotic_01','fourByFour',0,0,0,0,7000,3,0,'social_imagedesigner_exotic_01',' ','imagedesigner',20000,60000,' ',0,' ',' ','none',' ',' ','face=1',' ',' ',1,0),
 (593,'social_imagedesigner_exotic_03','social_imagedesigner_exotic_02','fourByFour',0,0,0,0,8000,2,0,'social_imagedesigner_exotic_02',' ','imagedesigner',30000,80000,' ',0,' ',' ','none',' ',' ','face=2',' ',' ',1,0),
 (594,'social_imagedesigner_exotic_04','social_imagedesigner_exotic_03','fourByFour',0,1,0,0,9000,1,0,'social_imagedesigner_exotic_03',' ','imagedesigner',40000,80000,' ',0,' ',' ','none',' ',' ','face=2',' ',' ',1,0),
 (595,'social_imagedesigner_bodyform_01','social_imagedesigner','fourByFour',0,0,0,0,6000,4,0,'social_imagedesigner_novice',' ','imagedesigner',10000,40000,' ',0,' ',' ','none',' ',' ','body=1',' ',' ',1,0),
 (596,'social_imagedesigner_bodyform_02','social_imagedesigner_bodyform_01','fourByFour',0,0,0,0,7000,3,0,'social_imagedesigner_bodyform_01',' ','imagedesigner',20000,60000,' ',0,' ',' ','none',' ',' ','body=1',' ',' ',1,0),
 (597,'social_imagedesigner_bodyform_03','social_imagedesigner_bodyform_02','fourByFour',0,0,0,0,8000,2,0,'social_imagedesigner_bodyform_02',' ','imagedesigner',30000,80000,' ',0,' ',' ','none',' ',' ','body=2',' ',' ',1,0),
 (598,'social_imagedesigner_bodyform_04','social_imagedesigner_bodyform_03','fourByFour',0,1,0,0,9000,1,0,'social_imagedesigner_bodyform_03',' ','imagedesigner',40000,80000,' ',0,' ',' ','none',' ',' ','body=2',' ',' ',1,0),
 (599,'social_imagedesigner_markings_01','social_imagedesigner','fourByFour',0,0,0,0,6000,4,0,'social_imagedesigner_novice',' ','imagedesigner',10000,40000,' ',0,' ',' ','none',' ',' ','markings=1',' ',' ',1,0),
 (600,'social_imagedesigner_markings_02','social_imagedesigner_markings_01','fourByFour',0,0,0,0,7000,3,0,'social_imagedesigner_markings_01',' ','imagedesigner',20000,60000,' ',0,' ',' ','none',' ',' ','markings=1',' ',' ',1,0),
 (601,'social_imagedesigner_markings_03','social_imagedesigner_markings_02','fourByFour',0,0,0,0,8000,2,0,'social_imagedesigner_markings_02',' ','imagedesigner',30000,80000,' ',0,' ',' ','none',' ',' ','markings=2',' ',' ',1,0),
 (602,'social_imagedesigner_markings_04','social_imagedesigner_markings_03','fourByFour',0,1,0,0,9000,1,0,'social_imagedesigner_markings_03',' ','imagedesigner',40000,80000,' ',0,' ',' ','none',' ',' ','markings=2',' ',' ',1,0),
 (603,'outdoors_squadleader','outdoors','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (604,'outdoors_squadleader_novice','outdoors_squadleader','fourByFour',0,1,0,0,5000,6,0,'outdoors_scout_movement_04,outdoors_scout_camp_04,combat_marksman_support_04',' ','combat_general',7500,20000,' ',0,' ',' ','none',' ','serversysgroup',' ',' ',' ',1,0),
 (605,'outdoors_squadleader_master','outdoors_squadleader','fourByFour',0,1,0,0,10000,1,0,'outdoors_squadleader_movement_04,outdoors_squadleader_offense_04,outdoors_squadleader_defense_04,outdoors_squadleader_support_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','group_melee_defense=5,group_ranged_defense=5,group_burst_run=10,group_slope_move=10',' ',' ',1,0),
 (606,'outdoors_squadleader_movement_01','outdoors_squadleader','fourByFour',0,0,0,0,6000,5,0,'outdoors_squadleader_novice',' ','squadleader',175000,500000,' ',0,' ',' ','none',' ',' ','group_slope_move=25',' ',' ',1,0),
 (607,'outdoors_squadleader_movement_02','outdoors_squadleader_movement_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_squadleader_movement_01',' ','squadleader',250000,700000,' ',0,' ',' ','none',' ',' ','group_burst_run=25',' ',' ',1,0),
 (608,'outdoors_squadleader_movement_03','outdoors_squadleader_movement_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_squadleader_movement_02',' ','squadleader',350000,900000,' ',0,' ',' ','none',' ',' ','group_slope_move=25',' ',' ',1,0),
 (609,'outdoors_squadleader_movement_04','outdoors_squadleader_movement_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_squadleader_movement_03',' ','squadleader',450000,900000,' ',0,' ',' ','none',' ',' ','group_burst_run=25',' ',' ',1,0),
 (610,'outdoors_squadleader_offense_01','outdoors_squadleader','fourByFour',0,0,0,0,6000,5,0,'outdoors_squadleader_novice',' ','squadleader',175000,500000,' ',0,' ',' ','none',' ','steadyaim',' ',' ',' ',1,0),
 (611,'outdoors_squadleader_offense_02','outdoors_squadleader_offense_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_squadleader_offense_01',' ','squadleader',250000,700000,' ',0,' ',' ','none',' ',' ','steadyaim=10',' ',' ',1,0),
 (612,'outdoors_squadleader_offense_03','outdoors_squadleader_offense_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_squadleader_offense_02',' ','squadleader',350000,900000,' ',0,' ',' ','none',' ','volleyFire',' ',' ',' ',1,0),
 (613,'outdoors_squadleader_offense_04','outdoors_squadleader_offense_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_squadleader_offense_03',' ','squadleader',450000,900000,' ',0,' ',' ','none',' ',' ','volley=10',' ',' ',1,0),
 (614,'outdoors_squadleader_defense_01','outdoors_squadleader','fourByFour',0,0,0,0,6000,5,0,'outdoors_squadleader_novice',' ','squadleader',175000,500000,' ',0,' ',' ','none',' ','formup',' ',' ',' ',1,0),
 (615,'outdoors_squadleader_defense_02','outdoors_squadleader_defense_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_squadleader_defense_01',' ','squadleader',250000,700000,' ',0,' ',' ','none',' ',' ','group_melee_defense=10',' ',' ',1,0),
 (616,'outdoors_squadleader_defense_03','outdoors_squadleader_defense_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_squadleader_defense_02',' ','squadleader',350000,900000,' ',0,' ',' ','none',' ',' ','group_melee_defense=15',' ',' ',1,0),
 (617,'outdoors_squadleader_defense_04','outdoors_squadleader_defense_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_squadleader_defense_03',' ','squadleader',450000,900000,' ',0,' ',' ','none',' ','boostmorale',' ',' ',' ',1,0),
 (618,'outdoors_squadleader_support_01','outdoors_squadleader','fourByFour',0,0,0,0,6000,5,0,'outdoors_squadleader_novice',' ','squadleader',175000,500000,' ',0,' ',' ','none',' ','rally',' ',' ',' ',1,0),
 (619,'outdoors_squadleader_support_02','outdoors_squadleader_support_01','fourByFour',0,0,0,0,7000,4,0,'outdoors_squadleader_support_01',' ','squadleader',250000,700000,' ',0,' ',' ','none',' ',' ','group_ranged_defense=10',' ',' ',1,0),
 (620,'outdoors_squadleader_support_03','outdoors_squadleader_support_02','fourByFour',0,0,0,0,8000,3,0,'outdoors_squadleader_support_02',' ','squadleader',350000,900000,' ',0,' ',' ','none',' ','retreat',' ',' ',' ',1,0),
 (621,'outdoors_squadleader_support_04','outdoors_squadleader_support_03','fourByFour',0,1,0,0,9000,2,0,'outdoors_squadleader_support_03',' ','squadleader',450000,900000,' ',0,' ',' ','none',' ',' ','group_ranged_defense=15',' ',' ',1,0),
 (622,'social_politician','social','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (623,'social_politician_novice','social_politician','fourByFour',0,1,0,0,100,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','place_cityhall,manage_taxes,grantZoningRights','private_place_cityhall=100',' ',' ',1,0),
 (624,'social_politician_master','social_politician','fourByFour',0,1,0,0,5000,0,0,'social_politician_fiscal_04,social_politician_martial_04,social_politician_civic_04,social_politician_urban_04',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (625,'social_politician_fiscal_01','social_politician','fourByFour',0,0,0,0,1000,0,0,'social_politician_novice',' ','political',1000,20000,' ',0,' ',' ','none',' ','city_map',' ',' ',' ',1,0),
 (626,'social_politician_fiscal_02','social_politician_fiscal_01','fourByFour',0,0,0,0,2000,0,0,'social_politician_fiscal_01',' ','political',2500,40000,' ',0,' ',' ','none',' ','place_bank,place_shuttleport','private_place_bank=100,private_place_shuttleport=100',' ',' ',1,0),
 (627,'social_politician_fiscal_03','social_politician_fiscal_02','fourByFour',0,0,0,0,3000,0,0,'social_politician_fiscal_02',' ','political',5000,60000,' ',0,' ',' ','none',' ','city_spec_industry',' ',' ',' ',1,0),
 (628,'social_politician_fiscal_04','social_politician_fiscal_03','fourByFour',0,1,0,0,4000,0,0,'social_politician_fiscal_03',' ','political',10000,60000,' ',0,' ',' ','none',' ','city_spec_research',' ',' ',' ',1,0),
 (629,'social_politician_martial_01','social_politician','fourByFour',0,0,0,0,1000,0,0,'social_politician_novice',' ','political',1000,20000,' ',0,' ',' ','none',' ','manage_militia',' ',' ',' ',1,0),
 (630,'social_politician_martial_02','social_politician_martial_01','fourByFour',0,0,0,0,2000,0,0,'social_politician_martial_01',' ','political',2500,40000,' ',0,' ',' ','none',' ','place_cloning,city_spec_cloning','private_place_cloning=100',' ',' ',1,0),
 (631,'social_politician_martial_03','social_politician_martial_02','fourByFour',0,0,0,0,3000,0,0,'social_politician_martial_02',' ','political',5000,60000,' ',0,' ',' ','none',' ','city_spec_stronghold',' ',' ',' ',1,0),
 (632,'social_politician_martial_04','social_politician_martial_03','fourByFour',0,1,0,0,4000,0,0,'social_politician_martial_03',' ','political',10000,60000,' ',0,' ',' ','none',' ','place_faction_terminal',' ',' ',' ',1,0),
 (633,'social_politician_civic_01','social_politician','fourByFour',0,0,0,0,1000,0,0,'social_politician_novice',' ','political',1000,20000,' ',0,' ',' ','none',' ','installMissionTerminal',' ',' ',' ',1,0),
 (634,'social_politician_civic_02','social_politician_civic_01','fourByFour',0,0,0,0,2000,0,0,'social_politician_civic_01',' ','political',2500,40000,' ',0,' ',' ','none',' ','recruitSkillTrainer,place_garage','private_place_garage=100',' ',' ',1,0),
 (635,'social_politician_civic_03','social_politician_civic_02','fourByFour',0,0,0,0,3000,0,0,'social_politician_civic_02',' ','political',5000,60000,' ',0,' ',' ','none',' ','city_spec_entertainer,city_spec_doctor',' ',' ',' ',1,0),
 (636,'social_politician_civic_04','social_politician_civic_03','fourByFour',0,1,0,0,4000,0,0,'social_politician_civic_03',' ','political',10000,60000,' ',0,' ',' ','none',' ','city_spec_missions,city_spec_sample_rich',' ',' ',' ',1,0),
 (637,'social_politician_urban_01','social_politician','fourByFour',0,0,0,0,1000,0,0,'social_politician_novice',' ','political',1000,20000,' ',0,' ',' ','none',' ','place_streetlamp,place_statue',' ',' ',' ',1,0),
 (638,'social_politician_urban_02','social_politician_urban_01','fourByFour',0,0,0,0,2000,0,0,'social_politician_urban_01',' ','political',2500,40000,' ',0,' ',' ','none',' ','place_fountain',' ',' ',' ',1,0),
 (639,'social_politician_urban_03','social_politician_urban_02','fourByFour',0,0,0,0,3000,0,0,'social_politician_urban_02',' ','political',5000,60000,' ',0,' ',' ','none',' ','place_small_garden,place_medium_garden','private_place_small_garden=100,private_place_medium_garden=100',' ',' ',1,0),
 (640,'social_politician_urban_04','social_politician_urban_03','fourByFour',0,1,0,0,4000,0,0,'social_politician_urban_03',' ','political',10000,60000,' ',0,' ',' ','none',' ','place_large_garden,place_exotic_garden','private_place_large_garden=100,private_place_exotic_garden=100',' ',' ',1,0),
 (641,'social_language','social','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (642,'social_language_basic','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ',' ',' ',' ',' ',1,0),
 (643,'social_language_basic_speak','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ',' ','language_basic_speak=100',' ',' ',1,0),
 (644,'social_language_basic_comprehend','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_basic_comprehend=100',' ',' ',1,0),
 (645,'social_language_rodian','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (646,'social_language_rodian_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+rodese','language_rodian_speak=100',' ',' ',1,0),
 (647,'social_language_rodian_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_rodian_comprehend=100',' ',' ',1,0),
 (648,'social_language_trandoshan','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (649,'social_language_trandoshan_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+dosh','language_trandoshan_speak=100',' ',' ',1,0),
 (650,'social_language_trandoshan_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_trandoshan_comprehend=100',' ',' ',1,0),
 (651,'social_language_moncalamari','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (652,'social_language_moncalamari_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+moncalamarian','language_moncalamari_speak=100',' ',' ',1,0),
 (653,'social_language_moncalamari_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_moncalamari_comprehend=100',' ',' ',1,0),
 (654,'social_language_wookiee','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (655,'social_language_wookiee_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','wookiee','none',' ','language+shyriiwook','language_wookiee_speak=100',' ',' ',1,0),
 (656,'social_language_wookiee_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_wookiee_comprehend=100',' ',' ',1,0),
 (657,'social_language_bothan','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (658,'social_language_bothan_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+bothese','language_bothan_speak=100',' ',' ',1,0),
 (659,'social_language_bothan_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_bothan_comprehend=100',' ',' ',1,0),
 (660,'social_language_twilek','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (661,'social_language_twilek_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+ryl','language_twilek_speak=100',' ',' ',1,0),
 (662,'social_language_twilek_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_twilek_comprehend=100',' ',' ',1,0),
 (663,'social_language_zabrak','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (664,'social_language_zabrak_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+zabrak','language_zabrak_speak=100',' ',' ',1,0),
 (665,'social_language_zabrak_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_zabrak_comprehend=100',' ',' ',1,0),
 (666,'social_language_lekku','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (667,'social_language_lekku_speak','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','twilek','none',' ','language+lekku','language_lekku_speak=100',' ',' ',1,0),
 (668,'social_language_lekku_comprehend','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','twilek','none',' ',' ','language_lekku_comprehend=100',' ',' ',1,0),
 (669,'social_language_ithorian','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (670,'social_language_ithorian_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+ithorian','language_ithorian_speak=100',' ',' ',1,0),
 (671,'social_language_ithorian_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_ithorian_comprehend=100',' ',' ',1,0),
 (672,'social_language_sullustan','social_language','fourByFour',0,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (673,'social_language_sullustan_speak','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ','bothan,human,moncalamari,rodian,trandoshan,twilek,zabrak','none',' ','language+sullustan','language_sullustan_speak=100',' ',' ',1,0),
 (674,'social_language_sullustan_comprehend','social_language','fourByFour',0,0,0,0,1000,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ','language_sullustan_comprehend=100',' ',' ',1,0),
 (675,'species',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',1,0),
 (676,'species_bothan','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','bothan','none',' ','cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','camouflage=15,take_cover=10',' ',' ',1,0),
 (677,'species_human','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','human','none',' ','cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','leadership=10,general_experimentation=15',' ',' ',1,0),
 (678,'species_moncal','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','moncal','none',' ','cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','alert=15,weapon_assembly=10,structure_assembly=10',' ',' ',1,0),
 (679,'species_rodian','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','rodian','none',' ','cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','blind_defense=15,onehandmelee_accuracy=10,twohandmelee_accuracy=10,weapon_assembly=10',' ',' ',1,0),
 (680,'species_trandoshan','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','trandoshan','none',' ','regeneration,cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','unarmed_accuracy=10,unarmed_speed=5,unarmed_damage=15,melee_defense=10,creature_harvesting=10,private_innate_regeneration=1',' ',' ',1,0),
 (681,'species_twilek','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','twilek','none',' ','cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','healing_dance_wound=15,healing_music_wound=5,healing_dance_shock=15,healing_music_shock=5',' ',' ',1,0),
 (682,'species_wookiee','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','wookiee','none',' ','wookieeRoar,cert_rifle_bowcaster,cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','trapping=10,tame_bonus=10,rescue=10,warcry=10,private_innate_roar=1','craftWookieItems',' ',1,0),
 (683,'species_zabrak','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','zabrak','none',' ','vitalize,equilibrium,cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','dizzy_defense=10,stun_defense=10,intimidate_defense=10,anti_shock=5,private_innate_equilibrium=1,private_innate_vitalize=1',' ',' ',1,0),
 (684,'species_ithorian','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','ithorian','none',' ','cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','dizzy_defense=10,stun_defense=10,tame_bonus=10,melee_defense=10,chassis_assembly=10,power_systems=10,shields_assembly=10,advanced_assembly=10',' ',' ',1,0),
 (685,'species_sullustan','species','fourByFour',1,0,0,0,0,0,0,' ',' ','unobtainable',1,0,' ',0,' ','sullustan','none',' ','space_navigator,cert_knife_stone,cert_knife_survival,cert_lance_staff_wood_s1,cert_axe_heavy_duty,cert_rifle_cdef,cert_pistol_cdef,cert_carbine_cdef,cert_grenade_fragmentation_light,throwgrenade','engine_assembly=10,booster_assembly=10,weapon_systems=10,trapping=10,creature_harvesting=10',' ',' ',1,0),
 (686,'jedi',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',0,0),
 (687,'jedi_padawan','jedi','fourByFour',1,0,1,1,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',0,0),
 (688,'jedi_padawan_novice','jedi_padawan','fourByFour',1,1,0,1,0,250,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ','saberSlash1,healBattleFatigueSelf1,cert_onehandlightsaber,sample,survey','jedi_force_power_max=200,jedi_force_power_regen=1,jedi_saber_assembly=25,onehandlightsaber_accuracy=30,onehandlightsaber_speed=30,saber_block=5,onehandlightsaber_toughness=5,surveying=50,private_jedi_difficulty=1000','craftJediTool,craftSaberOneHand1',' ',0,0),
 (689,'jedi_padawan_master','jedi_padawan','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_saber_04,jedi_padawan_healing_04,jedi_padawan_force_power_04,jedi_padawan_force_manipulation_04',' ','jedi_general',1500000,4000000,' ',0,' ',' ','none',' ','saberSlash2,saber1hComboHit2,saber1hHeadHit2,healBattleFatigueSelf2,saber1hFlurry','jedi_force_power_max=200,jedi_force_power_regen=1,onehandlightsaber_accuracy=20,onehandlightsaber_speed=10,forcethrow_accuracy=30,saber_block=6,onehandlightsaber_toughness=10,private_jedi_difficulty=500,forceknockdown_accuracy=20',' ',' ',0,0);
INSERT INTO `swgemu`.`skills` VALUES  (690,'jedi_padawan_saber_01','jedi_padawan','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_novice',' ','combat_meleespecialize_onehandlightsaber',2500,20000,' ',0,' ',' ','none',' ','saber1hHit1','onehandlightsaber_accuracy=20,onehandlightsaber_speed=10,onehandlightsaber_toughness=2,private_jedi_difficulty=100','craftSaberOneHand2',' ',0,0),
 (691,'jedi_padawan_saber_02','jedi_padawan_saber_01','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_saber_01',' ','combat_meleespecialize_onehandlightsaber',15000,30000,' ',0,' ',' ','none',' ','saber1hComboHit1','onehandlightsaber_accuracy=20,onehandlightsaber_speed=10,onehandlightsaber_toughness=2,private_jedi_difficulty=100','craftSaberOneHand3',' ',0,0),
 (692,'jedi_padawan_saber_03','jedi_padawan_saber_02','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_saber_02',' ','combat_meleespecialize_onehandlightsaber',25000,80000,' ',0,' ',' ','none',' ','saber1hHeadHit1','onehandlightsaber_accuracy=20,onehandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=2,private_jedi_difficulty=100','craftSaberOneHand4',' ',0,0),
 (693,'jedi_padawan_saber_04','jedi_padawan_saber_03','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_saber_03',' ','combat_meleespecialize_onehandlightsaber',75000,200000,' ',0,' ',' ','none',' ','saber1hHit2','onehandlightsaber_accuracy=20,onehandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=2,private_jedi_difficulty=100','craftSaberOneHand5',' ',0,0),
 (694,'jedi_padawan_healing_01','jedi_padawan','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_novice',' ','jedi_general',20000,500000,' ',0,' ',' ','none',' ','healHealthSelf1,healHealthWoundSelf1',' ',' ',' ',0,0),
 (695,'jedi_padawan_healing_02','jedi_padawan_healing_01','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_healing_01',' ','jedi_general',200000,1000000,' ',0,' ',' ','none',' ','healActionSelf1,healActionWoundSelf1',' ',' ',' ',0,0),
 (696,'jedi_padawan_healing_03','jedi_padawan_healing_02','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_healing_02',' ','jedi_general',400000,1500000,' ',0,' ',' ','none',' ','healMindSelf1,healMindWoundSelf1',' ',' ',' ',0,0),
 (697,'jedi_padawan_healing_04','jedi_padawan_healing_03','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_healing_03',' ','jedi_general',800000,2000000,' ',0,' ',' ','none',' ','healAllSelf1',' ',' ',' ',0,0),
 (698,'jedi_padawan_force_power_01','jedi_padawan','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_novice',' ','jedi_general',50000,500000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=100,jedi_force_power_regen=1,private_jedi_difficulty=100',' ',' ',0,0),
 (699,'jedi_padawan_force_power_02','jedi_padawan_force_power_01','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_force_power_01',' ','jedi_general',200000,1000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=100,jedi_force_power_regen=1,private_jedi_difficulty=100',' ',' ',0,0),
 (700,'jedi_padawan_force_power_03','jedi_padawan_force_power_02','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_force_power_02',' ','jedi_general',400000,1500000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=100,jedi_force_power_regen=1,private_jedi_difficulty=100',' ',' ',0,0),
 (701,'jedi_padawan_force_power_04','jedi_padawan_force_power_03','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_force_power_03',' ','jedi_general',800000,2000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=100,jedi_force_power_regen=1,private_jedi_difficulty=100',' ',' ',0,0),
 (702,'jedi_padawan_force_manipulation_01','jedi_padawan','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_novice',' ','jedi_general',50000,500000,' ',0,' ',' ','none',' ','forceRun1',' ',' ',' ',0,0),
 (703,'jedi_padawan_force_manipulation_02','jedi_padawan_force_manipulation_01','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_force_manipulation_01',' ','jedi_general',200000,1000000,' ',0,' ',' ','none',' ','forceKnockdown1','forceknockdown_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (704,'jedi_padawan_force_manipulation_03','jedi_padawan_force_manipulation_02','fourByFour',1,0,0,1,0,0,0,'jedi_padawan_force_manipulation_02',' ','jedi_general',400000,1500000,' ',0,' ',' ','none',' ','mindBlast1','mindblast_accuracy=30',' ',' ',0,0),
 (705,'jedi_padawan_force_manipulation_04','jedi_padawan_force_manipulation_03','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_force_manipulation_03',' ','jedi_general',800000,2000000,' ',0,' ',' ','none',' ','forceThrow1','forcethrow_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (706,'jedi_light_side_journeyman','jedi','fourByFour',1,0,1,1,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',0,0),
 (707,'jedi_light_side_journeyman_novice','jedi_light_side_journeyman','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_master','jedi_dark_side_journeyman_novice','jedi_general',3200000,4000000,' ',0,' ',' ','none',' ','healAllOther1,mindBlast2,saber2hHit1,saberThrow1,cert_twohandlightsaber,forceCurePoison,forceCureDisease,','jedi_force_power_max=400,jedi_force_power_regen=2,jedi_saber_assembly=25,twohandlightsaber_accuracy=3,twohandlightsaber_speed=30,mindblast_accuracy=60,saber_block=5,onehandlightsaber_toughness=5,twohandlightsaber_toughness=10,private_jedi_difficulty=500','craftSaberTwoHand1',' ',0,0),
 (708,'jedi_light_side_journeyman_master','jedi_light_side_journeyman','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_journeyman_saber_04,jedi_light_side_journeyman_healing_04,jedi_light_side_journeyman_force_power_04,jedi_light_side_journeyman_force_manipulation_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','none',' ','saber2hHit3,saber2hFrenzy,saber2hBodyHit2,saberThrow2','jedi_force_power_max=400,jedi_force_power_regen=2,twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=12,twohandlightsaber_toughness=10,private_jedi_difficulty=1200',' ',' ',0,0),
 (709,'jedi_light_side_journeyman_saber_01','jedi_light_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_novice',' ','combat_meleespecialize_twohandlightsaber',150000,300000,' ',0,' ',' ','none',' ','saber2hBodyHit1','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100','craftSaberTwoHand2',' ',0,0),
 (710,'jedi_light_side_journeyman_saber_02','jedi_light_side_journeyman_saber_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_saber_01',' ','combat_meleespecialize_twohandlightsaber',250000,400000,' ',0,' ',' ','none',' ','saber2hSweep1','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100','craftSaberTwoHand3',' ',0,0),
 (711,'jedi_light_side_journeyman_saber_03','jedi_light_side_journeyman_saber_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_saber_02',' ','combat_meleespecialize_twohandlightsaber',350000,500000,' ',0,' ',' ','none',' ','saber2hHit2','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100','craftSaberTwoHand4',' ',0,0),
 (712,'jedi_light_side_journeyman_saber_04','jedi_light_side_journeyman_saber_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_journeyman_saber_03',' ','combat_meleespecialize_twohandlightsaber',450000,600000,' ',0,' ',' ','none',' ','saber2hSweep2','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100','craftSaberTwoHand5',' ',0,0),
 (713,'jedi_light_side_journeyman_healing_01','jedi_light_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','healHealthSelf2,healHealthWoundOther1,healHealthWoundSelf2',' ',' ',' ',0,0),
 (714,'jedi_light_side_journeyman_healing_02','jedi_light_side_journeyman_healing_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_healing_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','healActionWoundOther1,healActionSelf2,healActionWoundSelf2',' ',' ',' ',0,0),
 (715,'jedi_light_side_journeyman_healing_03','jedi_light_side_journeyman_healing_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_healing_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','healMindSelf2,healMindWoundOther1,healMindWoundSelf2',' ',' ',' ',0,0),
 (716,'jedi_light_side_journeyman_healing_04','jedi_light_side_journeyman_healing_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_journeyman_healing_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','healAllSelf2,healAllOther2',' ',' ',' ',0,0),
 (717,'jedi_light_side_journeyman_force_power_01','jedi_light_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','animalScare','jedi_force_power_max=250,jedi_force_power_regen=2',' ',' ',0,0),
 (718,'jedi_light_side_journeyman_force_power_02','jedi_light_side_journeyman_force_power_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_force_power_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','animalCalm','jedi_force_power_max=250,jedi_force_power_regen=2',' ',' ',0,0),
 (719,'jedi_light_side_journeyman_force_power_03','jedi_light_side_journeyman_force_power_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_force_power_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','animalAttack','jedi_force_power_max=250,jedi_force_power_regen=2',' ',' ',0,0),
 (720,'jedi_light_side_journeyman_force_power_04','jedi_light_side_journeyman_force_power_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_journeyman_force_power_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','jediMindTrick','jedi_force_power_max=250,jedi_force_power_regen=2',' ',' ',0,0),
 (721,'jedi_light_side_journeyman_force_manipulation_01','jedi_light_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','forceLightningSingle1','private_force_lightning_single_power=1,forcelightning_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (722,'jedi_light_side_journeyman_force_manipulation_02','jedi_light_side_journeyman_force_manipulation_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_force_manipulation_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','forceKnockdown2','forceknockdown_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (723,'jedi_light_side_journeyman_force_manipulation_03','jedi_light_side_journeyman_force_manipulation_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_journeyman_force_manipulation_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','forceThrow2','forcethrow_accuracy=30,forceknockdown_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (724,'jedi_light_side_journeyman_force_manipulation_04','jedi_light_side_journeyman_force_manipulation_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_journeyman_force_manipulation_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','forceLightningSingle2','private_force_lightning_single_power=2,forcelightning_accuracy=30,forcethrow_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (725,'jedi_light_side_master','jedi','fourByFour',1,0,1,1,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',0,0),
 (726,'jedi_light_side_master_novice','jedi_light_side_master','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_journeyman_master',' ','jedi_general',3200000,4000000,' ',0,' ',' ','none',' ','healStatesSelf,stopBleeding,forceRun2,forceWeaken1,saberPolearmHit1,cert_polearmlightsaber,saberPolearmSpinAttack1','jedi_force_power_max=500,jedi_force_power_regen=4,jedi_saber_assembly=50,polearmlightsaber_speed=30,polearmlightsaber_accuracy=30,forceweaken_accuracy=50,saber_block=10,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,polearmlightsaber_toughness=30,private_jedi_difficulty=1000','craftSaberPolearm1',' ',0,0),
 (727,'jedi_light_side_master_master','jedi_light_side_master','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_master_saber_04,jedi_light_side_master_healing_04,jedi_light_side_master_force_power_04,jedi_light_side_master_force_manipulation_04',' ',' ',0,0,' ',0,' ',' ','none',' ','totalHealOther,saberPolearmDervish,forceChoke','jedi_force_power_max=500,jedi_force_power_regen=4,private_force_lightning_cone_power=1,private_force_lightning_single_power=1,polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,force_choke=5,private_jedi_difficulty=1000',' ',' ',0,0),
 (728,'jedi_light_side_master_saber_01','jedi_light_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_novice',' ','combat_meleespecialize_polearmlightsaber',150000,300000,' ',0,' ',' ','none',' ','saberPolearmLegHit1','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,onehandlightsaber_toughness=2,twohandlightsaber_toughness=5,polearmlightsaber_toughness=5,private_jedi_difficulty=125','craftSaberPolearm2',' ',0,0),
 (729,'jedi_light_side_master_saber_02','jedi_light_side_master_saber_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_saber_01',' ','combat_meleespecialize_polearmlightsaber',250000,400000,' ',0,' ',' ','none',' ','saberPolearmHit2','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,polearmlightsaber_toughness=5,private_jedi_difficulty=125','craftSaberPolearm3',' ',0,0),
 (730,'jedi_light_side_master_saber_03','jedi_light_side_master_saber_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_saber_02',' ','combat_meleespecialize_polearmlightsaber',350000,500000,' ',0,' ',' ','none',' ','saberPolearmLegHit2','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,twohandlightsaber_toughness=5,polearmlightsaber_toughness=5,private_jedi_difficulty=125','craftSaberPolearm4',' ',0,0),
 (731,'jedi_light_side_master_saber_04','jedi_light_side_master_saber_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_master_saber_03',' ','combat_meleespecialize_polearmlightsaber',450000,600000,' ',0,' ',' ','none',' ','saberPolearmSpinAttack2','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,polearmlightsaber_toughness=10,private_jedi_difficulty=125','craftSaberPolearm5',' ',0,0),
 (732,'jedi_light_side_master_healing_01','jedi_light_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','healHealthWoundOther2',' ',' ',' ',0,0),
 (733,'jedi_light_side_master_healing_02','jedi_light_side_master_healing_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_healing_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','healActionWoundOther2',' ',' ',' ',0,0),
 (734,'jedi_light_side_master_healing_03','jedi_light_side_master_healing_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_healing_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','healMindWoundOther2',' ',' ',' ',0,0),
 (735,'jedi_light_side_master_healing_04','jedi_light_side_master_healing_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_master_healing_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','totalHealSelf,healStatesOther',' ',' ',' ',0,0),
 (736,'jedi_light_side_master_force_power_01','jedi_light_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=250,jedi_force_power_regen=8',' ',' ',0,0),
 (737,'jedi_light_side_master_force_power_02','jedi_light_side_master_force_power_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_force_power_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=250,jedi_force_power_regen=8',' ',' ',0,0),
 (738,'jedi_light_side_master_force_power_03','jedi_light_side_master_force_power_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_force_power_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=250,jedi_force_power_regen=8',' ',' ',0,0),
 (739,'jedi_light_side_master_force_power_04','jedi_light_side_master_force_power_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_master_force_power_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=250,jedi_force_power_regen=8',' ',' ',0,0),
 (740,'jedi_light_side_master_force_manipulation_01','jedi_light_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','forceLightningCone1','private_force_lightning_cone_power=2,forcelightning_accuracy=30',' ',' ',0,0),
 (741,'jedi_light_side_master_force_manipulation_02','jedi_light_side_master_force_manipulation_01','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_force_manipulation_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','forceIntimidate',' ',' ',' ',0,0),
 (742,'jedi_light_side_master_force_manipulation_03','jedi_light_side_master_force_manipulation_02','fourByFour',1,0,0,1,0,0,0,'jedi_light_side_master_force_manipulation_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','forceLightningCone2',' ',' ',' ',0,0),
 (743,'jedi_light_side_master_force_manipulation_04','jedi_light_side_master_force_manipulation_03','fourByFour',1,1,0,1,0,0,0,'jedi_light_side_master_force_manipulation_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','forceWeaken2','private_force_lightning_cone_power=2,forcelightning_accuracy=30,forceweaken_accuracy=50',' ',' ',0,0),
 (744,'jedi_dark_side_journeyman','jedi','fourByFour',1,0,1,1,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',0,0),
 (745,'jedi_dark_side_journeyman_novice','jedi_dark_side_journeyman','fourByFour',1,1,0,1,0,0,0,'jedi_padawan_master','jedi_light_side_journeyman_novice','jedi_general',3200000,4000000,' ',0,' ',' ','none',' ','healAllOther1,mindBlast2,saber2hHit1,saberThrow1,cert_twohandlightsaber,forceCurePoison,forceCureDisease,','jedi_force_power_max=400,jedi_force_power_regen=2,jedi_saber_assembly=25,twohandlightsaber_accuracy=3,twohandlightsaber_speed=30,mindblast_accuracy=60,saber_block=5,onehandlightsaber_toughness=5,twohandlightsaber_toughness=10,private_jedi_difficulty=500','craftSaberTwoHand1',' ',0,0),
 (746,'jedi_dark_side_journeyman_master','jedi_dark_side_journeyman','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_journeyman_saber_04,jedi_dark_side_journeyman_healing_04,jedi_dark_side_journeyman_force_power_04,jedi_dark_side_journeyman_force_manipulation_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','none',' ','saber2hHit3,saber2hFrenzy,saber2hBodyHit2,saberThrow2','jedi_force_power_max=400,jedi_force_power_regen=2,twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=12,twohandlightsaber_toughness=10,private_jedi_difficulty=1200',' ',' ',0,0),
 (747,'jedi_dark_side_journeyman_saber_01','jedi_dark_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_novice',' ','combat_meleespecialize_twohandlightsaber',150000,300000,' ',0,' ',' ','none',' ','saber2hBodyHit1','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100,private_jedi_difficulty=100','craftSaberTwoHand2',' ',0,0),
 (748,'jedi_dark_side_journeyman_saber_02','jedi_dark_side_journeyman_saber_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_saber_01',' ','combat_meleespecialize_twohandlightsaber',250000,400000,' ',0,' ',' ','none',' ','saber2hSweep1','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100,private_jedi_difficulty=100','craftSaberTwoHand3',' ',0,0),
 (749,'jedi_dark_side_journeyman_saber_03','jedi_dark_side_journeyman_saber_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_saber_02',' ','combat_meleespecialize_twohandlightsaber',350000,500000,' ',0,' ',' ','none',' ','saber2hHit2','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100,private_jedi_difficulty=100','craftSaberTwoHand4',' ',0,0),
 (750,'jedi_dark_side_journeyman_saber_04','jedi_dark_side_journeyman_saber_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_journeyman_saber_03',' ','combat_meleespecialize_twohandlightsaber',450000,600000,' ',0,' ',' ','none',' ','saber2hSweep2','twohandlightsaber_accuracy=20,twohandlightsaber_speed=10,saber_block=2,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,private_jedi_difficulty=100,private_jedi_difficulty=100','craftSaberTwoHand5',' ',0,0),
 (751,'jedi_dark_side_journeyman_healing_01','jedi_dark_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','healHealthSelf2,healHealthWoundOther1,healHealthWoundSelf2',' ',' ',' ',0,0),
 (752,'jedi_dark_side_journeyman_healing_02','jedi_dark_side_journeyman_healing_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_healing_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','healActionWoundOther1,healActionSelf2,healActionWoundSelf2',' ',' ',' ',0,0),
 (753,'jedi_dark_side_journeyman_healing_03','jedi_dark_side_journeyman_healing_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_healing_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','healMindSelf2,healMindWoundOther1,healMindWoundSelf2',' ',' ',' ',0,0),
 (754,'jedi_dark_side_journeyman_healing_04','jedi_dark_side_journeyman_healing_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_journeyman_healing_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','healAllSelf2,healAllOther2',' ',' ',' ',0,0),
 (755,'jedi_dark_side_journeyman_force_power_01','jedi_dark_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (756,'jedi_dark_side_journeyman_force_power_02','jedi_dark_side_journeyman_force_power_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_force_power_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (757,'jedi_dark_side_journeyman_force_power_03','jedi_dark_side_journeyman_force_power_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_force_power_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (758,'jedi_dark_side_journeyman_force_power_04','jedi_dark_side_journeyman_force_power_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_journeyman_force_power_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ',' ','jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (759,'jedi_dark_side_journeyman_force_manipulation_01','jedi_dark_side_journeyman','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','forceLightningSingle1','private_force_lightning_single_power=1,forcelightning_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (760,'jedi_dark_side_journeyman_force_manipulation_02','jedi_dark_side_journeyman_force_manipulation_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_force_manipulation_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','forceKnockdown2','forceknockdown_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (761,'jedi_dark_side_journeyman_force_manipulation_03','jedi_dark_side_journeyman_force_manipulation_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_journeyman_force_manipulation_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','forceThrow2','forcethrow_accuracy=30,forceknockdown_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (762,'jedi_dark_side_journeyman_force_manipulation_04','jedi_dark_side_journeyman_force_manipulation_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_journeyman_force_manipulation_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','forceLightningSingle2','private_force_lightning_single_power=2,forcelightning_accuracy=30,forcethrow_accuracy=30,private_jedi_difficulty=100',' ',' ',0,0),
 (763,'jedi_dark_side_master','jedi','fourByFour',1,0,1,1,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','none',' ',' ',' ',' ',' ',0,0),
 (764,'jedi_dark_side_master_novice','jedi_dark_side_master','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_journeyman_master',' ','jedi_general',3200000,4000000,' ',0,' ',' ','none',' ','healStatesSelf,stopBleeding,forceRun2,forceWeaken1,saberPolearmHit1,cert_polearmlightsaber,saberPolearmSpinAttack1','jedi_force_power_max=500,jedi_force_power_regen=4,jedi_saber_assembly=50,polearmlightsaber_speed=30,polearmlightsaber_accuracy=30,forceweaken_accuracy=50,saber_block=10,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,polearmlightsaber_toughness=30,private_jedi_difficulty=1000','craftSaberPolearm1',' ',0,0),
 (765,'jedi_dark_side_master_master','jedi_dark_side_master','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_master_saber_04,jedi_dark_side_master_healing_04,jedi_dark_side_master_force_power_04,jedi_dark_side_master_force_manipulation_04',' ',' ',0,0,' ',0,' ',' ','none',' ','totalHealOther,saberPolearmDervish,forceChoke','jedi_force_power_max=500,jedi_force_power_regen=4,private_force_lightning_cone_power=1,private_force_lightning_single_power=1,polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,force_choke=5,private_jedi_difficulty=1000',' ',' ',0,0),
 (766,'jedi_dark_side_master_saber_01','jedi_dark_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_novice',' ','combat_meleespecialize_polearmlightsaber',150000,300000,' ',0,' ',' ','none',' ','saberPolearmLegHit1','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,onehandlightsaber_toughness=2,twohandlightsaber_toughness=5,polearmlightsaber_toughness=5,private_jedi_difficulty=125','craftSaberPolearm2',' ',0,0),
 (767,'jedi_dark_side_master_saber_02','jedi_dark_side_master_saber_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_saber_01',' ','combat_meleespecialize_polearmlightsaber',250000,400000,' ',0,' ',' ','none',' ','saberPolearmHit2','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,onehandlightsaber_toughness=5,twohandlightsaber_toughness=5,polearmlightsaber_toughness=5,private_jedi_difficulty=125','craftSaberPolearm3',' ',0,0),
 (768,'jedi_dark_side_master_saber_03','jedi_dark_side_master_saber_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_saber_02',' ','combat_meleespecialize_polearmlightsaber',350000,500000,' ',0,' ',' ','none',' ','saberPolearmLegHit2','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,twohandlightsaber_toughness=5,polearmlightsaber_toughness=5,private_jedi_difficulty=125','craftSaberPolearm4',' ',0,0),
 (769,'jedi_dark_side_master_saber_04','jedi_dark_side_master_saber_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_master_saber_03',' ','combat_meleespecialize_polearmlightsaber',450000,600000,' ',0,' ',' ','none',' ','saberPolearmSpinAttack2','polearmlightsaber_accuracy=20,polearmlightsaber_speed=10,saber_block=5,polearmlightsaber_toughness=10,private_jedi_difficulty=125','craftSaberPolearm5',' ',0,0),
 (770,'jedi_dark_side_master_healing_01','jedi_dark_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','healHealthWoundOther2',' ',' ',' ',0,0),
 (771,'jedi_dark_side_master_healing_02','jedi_dark_side_master_healing_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_healing_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','healActionWoundOther2',' ',' ',' ',0,0),
 (772,'jedi_dark_side_master_healing_03','jedi_dark_side_master_healing_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_healing_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','healMindWoundOther2',' ',' ',' ',0,0),
 (773,'jedi_dark_side_master_healing_04','jedi_dark_side_master_healing_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_master_healing_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','totalHealSelf,healStatesOther',' ',' ',' ',0,0),
 (774,'jedi_dark_side_master_force_power_01','jedi_dark_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','animalScare','jedi_force_power_max=500,jedi_force_power_regen=2',' ',' ',0,0),
 (775,'jedi_dark_side_master_force_power_02','jedi_dark_side_master_force_power_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_force_power_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','animalCalm','jedi_force_power_max=500,jedi_force_power_regen=2',' ',' ',0,0),
 (776,'jedi_dark_side_master_force_power_03','jedi_dark_side_master_force_power_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_force_power_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','animalAttack','jedi_force_power_max=500,jedi_force_power_regen=2',' ',' ',0,0),
 (777,'jedi_dark_side_master_force_power_04','jedi_dark_side_master_force_power_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_master_force_power_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','jediMindTrick','jedi_force_power_max=500,jedi_force_power_regen=2',' ',' ',0,0),
 (778,'jedi_dark_side_master_force_manipulation_01','jedi_dark_side_master','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_novice',' ','jedi_general',200000,4000000,' ',0,' ',' ','none',' ','forceLightningCone1','private_force_lightning_cone_power=2,forcelightning_accuracy=30',' ',' ',0,0),
 (779,'jedi_dark_side_master_force_manipulation_02','jedi_dark_side_master_force_manipulation_01','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_force_manipulation_01',' ','jedi_general',400000,4000000,' ',0,' ',' ','none',' ','forceIntimidate',' ',' ',' ',0,0),
 (780,'jedi_dark_side_master_force_manipulation_03','jedi_dark_side_master_force_manipulation_02','fourByFour',1,0,0,1,0,0,0,'jedi_dark_side_master_force_manipulation_02',' ','jedi_general',800000,4000000,' ',0,' ',' ','none',' ','forceLightningCone2',' ',' ',' ',0,0),
 (781,'jedi_dark_side_master_force_manipulation_04','jedi_dark_side_master_force_manipulation_03','fourByFour',1,1,0,1,0,0,0,'jedi_dark_side_master_force_manipulation_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','none',' ','forceWeaken2','private_force_lightning_cone_power=2,forcelightning_accuracy=30,forceweaken_accuracy=50',' ',' ',0,0),
 (782,'force_sensitive',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (783,'force_sensitive_combat_prowess','force_sensitive','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (784,'force_sensitive_combat_prowess_novice','force_sensitive_combat_prowess','fourByFour',0,0,0,0,0,0,0,' ',' ','fs_combat',50000,5100000,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (785,'force_sensitive_combat_prowess_master','force_sensitive_combat_prowess','fourByFour',0,0,0,0,0,0,0,'force_sensitive_combat_prowess_ranged_accuracy_04,force_sensitive_combat_prowess_ranged_speed_04,force_sensitive_combat_prowess_melee_accuracy_04,force_sensitive_combat_prowess_melee_speed_04',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (786,'force_sensitive_combat_prowess_ranged_accuracy_01','force_sensitive_combat_prowess','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_novice',' ','fs_combat',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_accuracy=3',' ',' ',0,0),
 (787,'force_sensitive_combat_prowess_ranged_accuracy_02','force_sensitive_combat_prowess_ranged_accuracy_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_ranged_accuracy_01',' ','fs_combat',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_accuracy=3',' ',' ',0,0),
 (788,'force_sensitive_combat_prowess_ranged_accuracy_03','force_sensitive_combat_prowess_ranged_accuracy_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_ranged_accuracy_02',' ','fs_combat',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_accuracy=3',' ',' ',0,0),
 (789,'force_sensitive_combat_prowess_ranged_accuracy_04','force_sensitive_combat_prowess_ranged_accuracy_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_ranged_accuracy_03',' ','fs_combat',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_accuracy=3',' ',' ',0,0),
 (790,'force_sensitive_combat_prowess_ranged_speed_01','force_sensitive_combat_prowess','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_novice',' ','fs_combat',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_speed=3',' ',' ',0,0),
 (791,'force_sensitive_combat_prowess_ranged_speed_02','force_sensitive_combat_prowess_ranged_speed_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_ranged_speed_01',' ','fs_combat',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_speed=3',' ',' ',0,0),
 (792,'force_sensitive_combat_prowess_ranged_speed_03','force_sensitive_combat_prowess_ranged_speed_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_ranged_speed_02',' ','fs_combat',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_speed=3',' ',' ',0,0),
 (793,'force_sensitive_combat_prowess_ranged_speed_04','force_sensitive_combat_prowess_ranged_speed_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_ranged_speed_03',' ','fs_combat',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_speed=3',' ',' ',0,0),
 (794,'force_sensitive_combat_prowess_melee_accuracy_01','force_sensitive_combat_prowess','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_novice',' ','fs_combat',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_accuracy=3',' ',' ',0,0),
 (795,'force_sensitive_combat_prowess_melee_accuracy_02','force_sensitive_combat_prowess_melee_accuracy_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_melee_accuracy_01',' ','fs_combat',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_accuracy=3',' ',' ',0,0),
 (796,'force_sensitive_combat_prowess_melee_accuracy_03','force_sensitive_combat_prowess_melee_accuracy_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_melee_accuracy_02',' ','fs_combat',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_accuracy=3',' ',' ',0,0),
 (797,'force_sensitive_combat_prowess_melee_accuracy_04','force_sensitive_combat_prowess_melee_accuracy_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_melee_accuracy_03',' ','fs_combat',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_accuracy=3',' ',' ',0,0),
 (798,'force_sensitive_combat_prowess_melee_speed_01','force_sensitive_combat_prowess','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_novice',' ','fs_combat',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_speed=3',' ',' ',0,0),
 (799,'force_sensitive_combat_prowess_melee_speed_02','force_sensitive_combat_prowess_melee_speed_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_melee_speed_01',' ','fs_combat',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_speed=3',' ',' ',0,0),
 (800,'force_sensitive_combat_prowess_melee_speed_03','force_sensitive_combat_prowess_melee_speed_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_melee_speed_02',' ','fs_combat',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_speed=3',' ',' ',0,0),
 (801,'force_sensitive_combat_prowess_melee_speed_04','force_sensitive_combat_prowess_melee_speed_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_combat_prowess_melee_speed_03',' ','fs_combat',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_speed=3',' ',' ',0,0),
 (802,'force_sensitive_enhanced_reflexes','force_sensitive','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (803,'force_sensitive_enhanced_reflexes_novice','force_sensitive_enhanced_reflexes','fourByFour',0,0,0,0,0,0,0,' ',' ','fs_reflex',50000,5100000,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (804,'force_sensitive_enhanced_reflexes_master','force_sensitive_enhanced_reflexes','fourByFour',0,0,0,0,0,0,0,'force_sensitive_enhanced_reflexes_ranged_defense_04,force_sensitive_enhanced_reflexes_melee_defense_04,force_sensitive_enhanced_reflexes_vehicle_control_04,force_sensitive_enhanced_reflexes_survival_04',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (805,'force_sensitive_enhanced_reflexes_ranged_defense_01','force_sensitive_enhanced_reflexes','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_novice',' ','fs_reflex',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_defense=5',' ',' ',0,0),
 (806,'force_sensitive_enhanced_reflexes_ranged_defense_02','force_sensitive_enhanced_reflexes_ranged_defense_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_ranged_defense_01',' ','fs_reflex',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_defense=5',' ',' ',0,0),
 (807,'force_sensitive_enhanced_reflexes_ranged_defense_03','force_sensitive_enhanced_reflexes_ranged_defense_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_ranged_defense_02',' ','fs_reflex',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_defense=5',' ',' ',0,0),
 (808,'force_sensitive_enhanced_reflexes_ranged_defense_04','force_sensitive_enhanced_reflexes_ranged_defense_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_ranged_defense_03',' ','fs_reflex',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','ranged_defense=5',' ',' ',0,0),
 (809,'force_sensitive_enhanced_reflexes_melee_defense_01','force_sensitive_enhanced_reflexes','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_novice',' ','fs_reflex',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_defense=5',' ',' ',0,0),
 (810,'force_sensitive_enhanced_reflexes_melee_defense_02','force_sensitive_enhanced_reflexes_melee_defense_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_melee_defense_01',' ','fs_reflex',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_defense=5',' ',' ',0,0),
 (811,'force_sensitive_enhanced_reflexes_melee_defense_03','force_sensitive_enhanced_reflexes_melee_defense_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_melee_defense_02',' ','fs_reflex',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_defense=5',' ',' ',0,0),
 (812,'force_sensitive_enhanced_reflexes_melee_defense_04','force_sensitive_enhanced_reflexes_melee_defense_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_melee_defense_03',' ','fs_reflex',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','melee_defense=5',' ',' ',0,0),
 (813,'force_sensitive_enhanced_reflexes_vehicle_control_01','force_sensitive_enhanced_reflexes','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_novice',' ','fs_reflex',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_vehicle_control=5',' ',' ',0,0),
 (814,'force_sensitive_enhanced_reflexes_vehicle_control_02','force_sensitive_enhanced_reflexes_vehicle_control_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_vehicle_control_01',' ','fs_reflex',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_vehicle_control=5,force_vehicle_speed=1',' ',' ',0,0),
 (815,'force_sensitive_enhanced_reflexes_vehicle_control_03','force_sensitive_enhanced_reflexes_vehicle_control_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_vehicle_control_02',' ','fs_reflex',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_vehicle_control=5,force_vehicle_speed=1',' ',' ',0,0),
 (816,'force_sensitive_enhanced_reflexes_vehicle_control_04','force_sensitive_enhanced_reflexes_vehicle_control_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_vehicle_control_03',' ','fs_reflex',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_vehicle_control=5,force_vehicle_speed=1',' ',' ',0,0),
 (817,'force_sensitive_enhanced_reflexes_survival_01','force_sensitive_enhanced_reflexes','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_novice',' ','fs_reflex',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','camp=5,foraging=5',' ',' ',0,0),
 (818,'force_sensitive_enhanced_reflexes_survival_02','force_sensitive_enhanced_reflexes_survival_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_survival_01',' ','fs_reflex',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','trapping=5,mask_scent=5',' ',' ',0,0),
 (819,'force_sensitive_enhanced_reflexes_survival_03','force_sensitive_enhanced_reflexes_survival_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_survival_02',' ','fs_reflex',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','slope_move=5',' ',' ',0,0),
 (820,'force_sensitive_enhanced_reflexes_survival_04','force_sensitive_enhanced_reflexes_survival_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_enhanced_reflexes_survival_03',' ','fs_reflex',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','creature_knowledge=5,creature_harvesting=5',' ',' ',0,0),
 (821,'force_sensitive_crafting_mastery','force_sensitive','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (822,'force_sensitive_crafting_mastery_novice','force_sensitive_crafting_mastery','fourByFour',0,0,0,0,0,0,0,' ',' ','fs_crafting',50000,5100000,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (823,'force_sensitive_crafting_mastery_master','force_sensitive_crafting_mastery','fourByFour',0,0,0,0,0,0,0,'force_sensitive_crafting_mastery_experimentation_04,force_sensitive_crafting_mastery_assembly_04,force_sensitive_crafting_mastery_repair_04,force_sensitive_crafting_mastery_technique_04',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (824,'force_sensitive_crafting_mastery_experimentation_01','force_sensitive_crafting_mastery','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_novice',' ','fs_crafting',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_experimentation=5',' ',' ',0,0),
 (825,'force_sensitive_crafting_mastery_experimentation_02','force_sensitive_crafting_mastery_experimentation_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_experimentation_01',' ','fs_crafting',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_experimentation=5',' ',' ',0,0),
 (826,'force_sensitive_crafting_mastery_experimentation_03','force_sensitive_crafting_mastery_experimentation_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_experimentation_02',' ','fs_crafting',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_experimentation=5',' ',' ',0,0),
 (827,'force_sensitive_crafting_mastery_experimentation_04','force_sensitive_crafting_mastery_experimentation_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_experimentation_03',' ','fs_crafting',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_experimentation=5',' ',' ',0,0),
 (828,'force_sensitive_crafting_mastery_assembly_01','force_sensitive_crafting_mastery','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_novice',' ','fs_crafting',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_assembly=5',' ',' ',0,0),
 (829,'force_sensitive_crafting_mastery_assembly_02','force_sensitive_crafting_mastery_assembly_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_assembly_01',' ','fs_crafting',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_assembly=5',' ',' ',0,0),
 (830,'force_sensitive_crafting_mastery_assembly_03','force_sensitive_crafting_mastery_assembly_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_assembly_02',' ','fs_crafting',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_assembly=5',' ',' ',0,0),
 (831,'force_sensitive_crafting_mastery_assembly_04','force_sensitive_crafting_mastery_assembly_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_assembly_03',' ','fs_crafting',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_assembly=5',' ',' ',0,0),
 (832,'force_sensitive_crafting_mastery_repair_01','force_sensitive_crafting_mastery','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_novice',' ','fs_crafting',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_repair_bonus=5',' ',' ',0,0),
 (833,'force_sensitive_crafting_mastery_repair_02','force_sensitive_crafting_mastery_repair_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_repair_01',' ','fs_crafting',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_repair_bonus=5',' ',' ',0,0),
 (834,'force_sensitive_crafting_mastery_repair_03','force_sensitive_crafting_mastery_repair_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_repair_02',' ','fs_crafting',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_repair_bonus=5',' ',' ',0,0),
 (835,'force_sensitive_crafting_mastery_repair_04','force_sensitive_crafting_mastery_repair_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_repair_03',' ','fs_crafting',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_repair_bonus=5',' ',' ',0,0),
 (836,'force_sensitive_crafting_mastery_technique_01','force_sensitive_crafting_mastery','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_novice',' ','fs_crafting',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_failure_reduction=1',' ',' ',0,0),
 (837,'force_sensitive_crafting_mastery_technique_02','force_sensitive_crafting_mastery_technique_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_technique_01',' ','fs_crafting',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_failure_reduction=1',' ',' ',0,0),
 (838,'force_sensitive_crafting_mastery_technique_03','force_sensitive_crafting_mastery_technique_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_technique_02',' ','fs_crafting',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_failure_reduction=1',' ',' ',0,0),
 (839,'force_sensitive_crafting_mastery_technique_04','force_sensitive_crafting_mastery_technique_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_crafting_mastery_technique_03',' ','fs_crafting',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_failure_reduction=1',' ',' ',0,0),
 (840,'force_sensitive_heightened_senses','force_sensitive','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (841,'force_sensitive_heightened_senses_novice','force_sensitive_heightened_senses','fourByFour',0,0,0,0,0,0,0,' ',' ','fs_senses',50000,5100000,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (842,'force_sensitive_heightened_senses_master','force_sensitive_heightened_senses','fourByFour',0,0,0,0,0,0,0,'force_sensitive_heightened_senses_healing_04,force_sensitive_heightened_senses_surveying_04,force_sensitive_heightened_senses_persuasion_04,force_sensitive_heightened_senses_luck_04',' ',' ',0,0,' ',0,' ',' ','forceSensitive',' ',' ',' ',' ',' ',0,0),
 (843,'force_sensitive_heightened_senses_healing_01','force_sensitive_heightened_senses','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_novice',' ','fs_senses',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','healing_injury_treatment=5,healing_dance_wound=5,healing_music_wound=5',' ',' ',0,0),
 (844,'force_sensitive_heightened_senses_healing_02','force_sensitive_heightened_senses_healing_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_healing_01',' ','fs_senses',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','healing_injury_speed=5,healing_dance_wound=5,healing_music_wound=5',' ',' ',0,0),
 (845,'force_sensitive_heightened_senses_healing_03','force_sensitive_heightened_senses_healing_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_healing_02',' ','fs_senses',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','healing_injury_treatment=5,healing_dance_wound=5,healing_music_wound=5',' ',' ',0,0),
 (846,'force_sensitive_heightened_senses_healing_04','force_sensitive_heightened_senses_healing_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_healing_03',' ','fs_senses',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','healing_injury_speed=5,healing_dance_wound=5,healing_music_wound=5',' ',' ',0,0),
 (847,'force_sensitive_heightened_senses_surveying_01','force_sensitive_heightened_senses','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_novice',' ','fs_senses',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','surveying=5',' ',' ',0,0),
 (848,'force_sensitive_heightened_senses_surveying_02','force_sensitive_heightened_senses_surveying_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_surveying_01',' ','fs_senses',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','surveying=5',' ',' ',0,0),
 (849,'force_sensitive_heightened_senses_surveying_03','force_sensitive_heightened_senses_surveying_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_surveying_02',' ','fs_senses',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','surveying=5',' ',' ',0,0),
 (850,'force_sensitive_heightened_senses_surveying_04','force_sensitive_heightened_senses_surveying_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_surveying_03',' ','fs_senses',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','surveying=5',' ',' ',0,0),
 (851,'force_sensitive_heightened_senses_persuasion_01','force_sensitive_heightened_senses','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_novice',' ','fs_senses',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_persuade=5',' ',' ',0,0),
 (852,'force_sensitive_heightened_senses_persuasion_02','force_sensitive_heightened_senses_persuasion_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_persuasion_01',' ','fs_senses',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_persuade=5',' ',' ',0,0),
 (853,'force_sensitive_heightened_senses_persuasion_03','force_sensitive_heightened_senses_persuasion_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_persuasion_02',' ','fs_senses',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_persuade=5',' ',' ',0,0),
 (854,'force_sensitive_heightened_senses_persuasion_04','force_sensitive_heightened_senses_persuasion_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_persuasion_03',' ','fs_senses',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_persuade=5',' ',' ',0,0),
 (855,'force_sensitive_heightened_senses_luck_01','force_sensitive_heightened_senses','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_novice',' ','fs_senses',175000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_luck=1',' ',' ',0,0),
 (856,'force_sensitive_heightened_senses_luck_02','force_sensitive_heightened_senses_luck_01','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_luck_01',' ','fs_senses',250000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_luck=1',' ',' ',0,0),
 (857,'force_sensitive_heightened_senses_luck_03','force_sensitive_heightened_senses_luck_02','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_luck_02',' ','fs_senses',350000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_luck=1',' ',' ',0,0),
 (858,'force_sensitive_heightened_senses_luck_04','force_sensitive_heightened_senses_luck_03','fourByFour',0,0,0,0,0,1,0,'force_sensitive_heightened_senses_luck_03',' ','fs_senses',450000,5100000,' ',0,' ',' ','forceSensitive',' ',' ','force_luck=1',' ',' ',0,0),
 (859,'force_discipline',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','jedi',' ',' ',' ',' ',' ',0,0),
 (860,'force_discipline_light_saber','force_discipline','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','jedi',' ',' ',' ',' ',' ',0,0),
 (861,'force_discipline_light_saber_novice','force_discipline_light_saber','fourByFour',0,0,0,0,0,8,0,'force_title_jedi_rank_02',' ','jedi_general',20000,300000,' ',0,' ',' ','jedi',' ','saberPolearmHit1,saber1hHit1,saber2hHit1,cert_onehandlightsaber_gen1,cert_polearmlightsaber_gen1,cert_twohandlightsaber_gen1','onehandlightsaber_accuracy=25,onehandlightsaber_speed=25,twohandlightsaber_accuracy=25,twohandlightsaber_speed=25,polearmlightsaber_accuracy=25,polearmlightsaber_speed=25,saber_block=10,lightsaber_toughness=10,jedi_saber_assembly=10,jedi_saber_experimentation=10,private_onehandlightsaber_combat_difficulty=200,private_twohandlightsaber_combat_difficulty=200,private_polearmlightsaber_combat_difficulty=200,jedi_force_power_max=200,jedi_force_power_regen=1','craftSaberNovice',' ',0,0),
 (862,'force_discipline_light_saber_master','force_discipline_light_saber','fourByFour',0,0,0,0,0,1,0,'force_discipline_light_saber_one_hand_04,force_discipline_light_saber_two_hand_04,force_discipline_light_saber_polearm_04,force_discipline_light_saber_technique_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','jedi',' ','saberThrow3,saber1hFlurry2,saber2hPhantom,saberPolearmDervish2,cert_onehandlightsaber_gen4,cert_polearmlightsaber_gen4,cert_twohandlightsaber_gen4','onehandlightsaber_accuracy=25,onehandlightsaber_speed=25,twohandlightsaber_accuracy=25,twohandlightsaber_speed=25,polearmlightsaber_accuracy=25,polearmlightsaber_speed=25,saber_block=25,lightsaber_toughness=15,jedi_saber_assembly=30,jedi_saber_experimentation=25,jedi_force_power_max=500,jedi_force_power_regen=5','craftSaberMaster',' ',0,0),
 (863,'force_discipline_light_saber_one_hand_01','force_discipline_light_saber','fourByFour',0,0,0,0,0,8,0,'force_discipline_light_saber_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','saber1hHeadHit1,saber1hComboHit1','onehandlightsaber_accuracy=5,onehandlightsaber_speed=5,private_onehandlightsaber_combat_difficulty=200,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (864,'force_discipline_light_saber_one_hand_02','force_discipline_light_saber_one_hand_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_light_saber_one_hand_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','saber1hHit2,saber1hHeadHit2,cert_onehandlightsaber_gen2','onehandlightsaber_accuracy=10,onehandlightsaber_speed=10,private_onehandlightsaber_combat_difficulty=200,jedi_force_power_max=100,jedi_force_power_regen=1','craftSaberOneHand2',' ',0,0),
 (865,'force_discipline_light_saber_one_hand_03','force_discipline_light_saber_one_hand_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_light_saber_one_hand_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','saber1hComboHit2,saber1hHeadHit3','onehandlightsaber_accuracy=15,onehandlightsaber_speed=15,private_onehandlightsaber_combat_difficulty=200,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (866,'force_discipline_light_saber_one_hand_04','force_discipline_light_saber_one_hand_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_light_saber_one_hand_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','saber1hHit3,saber1hComboHit3,saber1hFlurry,cert_onehandlightsaber_gen3','onehandlightsaber_accuracy=20,onehandlightsaber_speed=20,private_onehandlightsaber_combat_difficulty=300,jedi_force_power_max=175,jedi_force_power_regen=2','craftSaberOneHand3',' ',0,0),
 (867,'force_discipline_light_saber_two_hand_01','force_discipline_light_saber','fourByFour',0,0,0,0,0,8,0,'force_discipline_light_saber_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','saber2hBodyHit1,saber2hSweep1','twohandlightsaber_accuracy=5,twohandlightsaber_speed=5,private_twohandlightsaber_combat_difficulty=200,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (868,'force_discipline_light_saber_two_hand_02','force_discipline_light_saber_two_hand_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_light_saber_two_hand_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','saber2hHit2,saber2hBodyHit2,cert_twohandlightsaber_gen2','twohandlightsaber_accuracy=10,twohandlightsaber_speed=10,private_twohandlightsaber_combat_difficulty=200,jedi_force_power_max=100,jedi_force_power_regen=1','craftSaberTwoHand2',' ',0,0),
 (869,'force_discipline_light_saber_two_hand_03','force_discipline_light_saber_two_hand_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_light_saber_two_hand_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','saber2hBodyHit3,saber2hSweep2','twohandlightsaber_accuracy=15,twohandlightsaber_speed=15,private_twohandlightsaber_combat_difficulty=200,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (870,'force_discipline_light_saber_two_hand_04','force_discipline_light_saber_two_hand_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_light_saber_two_hand_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','saber2hHit3,saber2hSweep3,saber2hFrenzy,cert_twohandlightsaber_gen3','twohandlightsaber_accuracy=20,twohandlightsaber_speed=20,private_twohandlightsaber_combat_difficulty=300,jedi_force_power_max=175,jedi_force_power_regen=2','craftSaberTwoHand3',' ',0,0),
 (871,'force_discipline_light_saber_polearm_01','force_discipline_light_saber','fourByFour',0,0,0,0,0,8,0,'force_discipline_light_saber_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','saberPolearmLegHit1,saberPolearmSpinAttack1','polearmlightsaber_accuracy=5,polearmlightsaber_speed=5,private_polearmlightsaber_combat_difficulty=200,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (872,'force_discipline_light_saber_polearm_02','force_discipline_light_saber_polearm_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_light_saber_polearm_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','saberPolearmHit2,saberPolearmLegHit2,cert_polearmlightsaber_gen2','polearmlightsaber_accuracy=10,polearmlightsaber_speed=10,private_polearmlightsaber_combat_difficulty=200,jedi_force_power_max=100,jedi_force_power_regen=1','craftSaberPoleArm2',' ',0,0),
 (873,'force_discipline_light_saber_polearm_03','force_discipline_light_saber_polearm_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_light_saber_polearm_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','saberPolearmLegHit3,saberPolearmSpinAttack2','polearmlightsaber_accuracy=15,polearmlightsaber_speed=15,private_polearmlightsaber_combat_difficulty=200,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (874,'force_discipline_light_saber_polearm_04','force_discipline_light_saber_polearm_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_light_saber_polearm_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','saberPolearmHit3,saberPolearmSpinAttack3,saberPolearmDervish,cert_polearmlightsaber_gen3','polearmlightsaber_accuracy=20,polearmlightsaber_speed=20,private_polearmlightsaber_combat_difficulty=300,jedi_force_power_max=175,jedi_force_power_regen=2','craftSaberPoleArm3',' ',0,0),
 (875,'force_discipline_light_saber_technique_01','force_discipline_light_saber','fourByFour',0,0,0,0,0,8,0,'force_discipline_light_saber_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','saberSlash1','saber_block=5,lightsaber_toughness=5,jedi_saber_assembly=15,jedi_saber_experimentation=10,private_onehandlightsaber_combat_difficulty=100,private_twohandlightsaber_combat_difficulty=100,private_polearmlightsaber_combat_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (876,'force_discipline_light_saber_technique_02','force_discipline_light_saber_technique_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_light_saber_technique_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','saberThrow1','saber_block=10,lightsaber_toughness=5,jedi_saber_assembly=15,jedi_saber_experimentation=15,private_onehandlightsaber_combat_difficulty=100,private_twohandlightsaber_combat_difficulty=100,private_polearmlightsaber_combat_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (877,'force_discipline_light_saber_technique_03','force_discipline_light_saber_technique_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_light_saber_technique_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','saberSlash2','saber_block=15,lightsaber_toughness=10,jedi_saber_assembly=15,jedi_saber_experimentation=20,private_onehandlightsaber_combat_difficulty=100,private_twohandlightsaber_combat_difficulty=100,private_polearmlightsaber_combat_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (878,'force_discipline_light_saber_technique_04','force_discipline_light_saber_technique_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_light_saber_technique_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','saberThrow2','saber_block=20,lightsaber_toughness=10,jedi_saber_assembly=15,jedi_saber_experimentation=20,private_onehandlightsaber_combat_difficulty=100,private_twohandlightsaber_combat_difficulty=100,private_polearmlightsaber_combat_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (879,'force_discipline_powers','force_discipline','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','jedi',' ',' ',' ',' ',' ',0,0),
 (880,'force_discipline_powers_novice','force_discipline_powers','fourByFour',0,0,0,0,0,8,0,'force_title_jedi_rank_02',' ','jedi_general',20000,300000,' ',0,' ',' ','jedi',' ','animalScare','private_jedi_difficulty=50,jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (881,'force_discipline_powers_master','force_discipline_powers','fourByFour',0,0,0,0,0,1,0,'force_discipline_powers_lightning_04,force_discipline_powers_mental_04,force_discipline_powers_debuff_04,force_discipline_powers_push_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','jedi',' ','jediMindTrick,forceChoke,forceKnockdown3','forceintimidate_accuracy=35,forcethrow_accuracy=30,forceknockdown_accuracy=35,forceweaken_accuracy=30,mindblast_accuracy=30,forcelightning_accuracy=30,force_choke=5,private_jedi_difficulty=200,jedi_force_power_max=500,jedi_force_power_regen=5',' ',' ',0,0),
 (882,'force_discipline_powers_lightning_01','force_discipline_powers','fourByFour',0,0,0,0,0,8,0,'force_discipline_powers_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','forceLightningSingle1','private_force_lightning_single_power=1,forcelightning_accuracy=20,private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (883,'force_discipline_powers_lightning_02','force_discipline_powers_lightning_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_powers_lightning_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceLightningCone1','private_force_lightning_cone_power=1,forcelightning_accuracy=20,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (884,'force_discipline_powers_lightning_03','force_discipline_powers_lightning_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_powers_lightning_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceLightningSingle2','private_force_lightning_single_power=2,forcelightning_accuracy=20,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (885,'force_discipline_powers_lightning_04','force_discipline_powers_lightning_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_powers_lightning_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceLightningCone2','private_force_lightning_cone_power=2,forcelightning_accuracy=20,private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (886,'force_discipline_powers_mental_01','force_discipline_powers','fourByFour',0,0,0,0,0,8,0,'force_discipline_powers_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','mindBlast1','mindblast_accuracy=20,private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0);
INSERT INTO `swgemu`.`skills` VALUES  (887,'force_discipline_powers_mental_02','force_discipline_powers_mental_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_powers_mental_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','animalCalm','mindblast_accuracy=20,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (888,'force_discipline_powers_mental_03','force_discipline_powers_mental_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_powers_mental_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','mindBlast2','mindblast_accuracy=20,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (889,'force_discipline_powers_mental_04','force_discipline_powers_mental_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_powers_mental_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','animalAttack','mindblast_accuracy=20,private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (890,'force_discipline_powers_debuff_01','force_discipline_powers','fourByFour',0,0,0,0,0,8,0,'force_discipline_powers_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','forceWeaken1','forceweaken_accuracy=20,private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (891,'force_discipline_powers_debuff_02','force_discipline_powers_debuff_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_powers_debuff_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceIntimidate1','forceweaken_accuracy=20,forceintimidate_accuracy=25,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (892,'force_discipline_powers_debuff_03','force_discipline_powers_debuff_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_powers_debuff_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceWeaken2','forceweaken_accuracy=20,forceintimidate_accuracy=25,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (893,'force_discipline_powers_debuff_04','force_discipline_powers_debuff_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_powers_debuff_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceIntimidate2','forceweaken_accuracy=20,forceintimidate_accuracy=25,private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (894,'force_discipline_powers_push_01','force_discipline_powers','fourByFour',0,0,0,0,0,8,0,'force_discipline_powers_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','forceThrow1','forcethrow_accuracy=20,private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (895,'force_discipline_powers_push_02','force_discipline_powers_push_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_powers_push_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceKnockdown1','forcethrow_accuracy=20,forceknockdown_accuracy=25,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (896,'force_discipline_powers_push_03','force_discipline_powers_push_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_powers_push_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceThrow2','forcethrow_accuracy=20,forceknockdown_accuracy=25,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (897,'force_discipline_powers_push_04','force_discipline_powers_push_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_powers_push_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceKnockdown2','forcethrow_accuracy=20,forceknockdown_accuracy=25,private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (898,'force_discipline_healing','force_discipline','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','jedi',' ',' ',' ',' ',' ',0,0),
 (899,'force_discipline_healing_novice','force_discipline_healing','fourByFour',0,0,0,0,0,8,0,'force_title_jedi_rank_02',' ','jedi_general',20000,300000,' ',0,' ',' ','jedi',' ','healHealthSelf1','private_jedi_difficulty=50,jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (900,'force_discipline_healing_master','force_discipline_healing','fourByFour',0,0,0,0,0,1,0,'force_discipline_healing_damage_04,force_discipline_healing_wound_04,force_discipline_healing_other_04,force_discipline_healing_states_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','jedi',' ','totalHealSelf,totalHealOther','private_jedi_difficulty=200,jedi_force_power_max=500,jedi_force_power_regen=5',' ',' ',0,0),
 (901,'force_discipline_healing_damage_01','force_discipline_healing','fourByFour',0,0,0,0,0,8,0,'force_discipline_healing_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','healMindSelf1,healActionSelf1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (902,'force_discipline_healing_damage_02','force_discipline_healing_damage_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_healing_damage_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','healAllSelf1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (903,'force_discipline_healing_damage_03','force_discipline_healing_damage_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_healing_damage_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','healMindSelf2,healActionSelf2,healHealthSelf2','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (904,'force_discipline_healing_damage_04','force_discipline_healing_damage_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_healing_damage_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','healAllSelf2','private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (905,'force_discipline_healing_wound_01','force_discipline_healing','fourByFour',0,0,0,0,0,8,0,'force_discipline_healing_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','healHealthWoundSelf1,healActionWoundSelf1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (906,'force_discipline_healing_wound_02','force_discipline_healing_wound_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_healing_wound_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','healMindWoundSelf1,healBattleFatigueSelf1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (907,'force_discipline_healing_wound_03','force_discipline_healing_wound_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_healing_wound_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','healActionWoundSelf2,healHealthWoundSelf2','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (908,'force_discipline_healing_wound_04','force_discipline_healing_wound_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_healing_wound_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','healBattleFatigueSelf2,healMindWoundSelf2','private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (909,'force_discipline_healing_other_01','force_discipline_healing','fourByFour',0,0,0,0,0,8,0,'force_discipline_healing_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','healMindWoundOther1,healHealthWoundOther1,healActionWoundOther1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (910,'force_discipline_healing_other_02','force_discipline_healing_other_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_healing_other_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','healAllOther1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (911,'force_discipline_healing_other_03','force_discipline_healing_other_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_healing_other_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','healHealthWoundOther2,healActionWoundOther2,healMindWoundOther2','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (912,'force_discipline_healing_other_04','force_discipline_healing_other_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_healing_other_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','healAllOther2,healStatesOther','private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (913,'force_discipline_healing_states_01','force_discipline_healing','fourByFour',0,0,0,0,0,8,0,'force_discipline_healing_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','stopBleeding','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (914,'force_discipline_healing_states_02','force_discipline_healing_states_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_healing_states_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceCureDisease','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (915,'force_discipline_healing_states_03','force_discipline_healing_states_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_healing_states_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceCurePoison','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (916,'force_discipline_healing_states_04','force_discipline_healing_states_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_healing_states_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','healStatesSelf','private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (917,'force_discipline_enhancements','force_discipline','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','jedi',' ',' ',' ',' ',' ',0,0),
 (918,'force_discipline_enhancements_novice','force_discipline_enhancements','fourByFour',0,0,0,0,0,8,0,'force_title_jedi_rank_02',' ','jedi_general',20000,300000,' ',0,' ',' ','jedi',' ','forceAbsorb1','private_jedi_difficulty=50,jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (919,'force_discipline_enhancements_master','force_discipline_enhancements','fourByFour',0,0,0,0,0,1,0,'force_discipline_enhancements_movement_04,force_discipline_enhancements_protection_04,force_discipline_enhancements_resistance_04,force_discipline_enhancements_synergy_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','jedi',' ','forceRun3,regainConsciousness','private_jedi_difficulty=200,jedi_force_power_max=500,jedi_force_power_regen=5',' ',' ',0,0),
 (920,'force_discipline_enhancements_movement_01','force_discipline_enhancements','fourByFour',0,0,0,0,0,8,0,'force_discipline_enhancements_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','forceSpeed1','private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (921,'force_discipline_enhancements_movement_02','force_discipline_enhancements_movement_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_enhancements_movement_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceRun1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (922,'force_discipline_enhancements_movement_03','force_discipline_enhancements_movement_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_enhancements_movement_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceSpeed2','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (923,'force_discipline_enhancements_movement_04','force_discipline_enhancements_movement_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_enhancements_movement_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceRun2','private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (924,'force_discipline_enhancements_protection_01','force_discipline_enhancements','fourByFour',0,0,0,0,0,8,0,'force_discipline_enhancements_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','forceFeedback1','private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (925,'force_discipline_enhancements_protection_02','force_discipline_enhancements_protection_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_enhancements_protection_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceArmor1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (926,'force_discipline_enhancements_protection_03','force_discipline_enhancements_protection_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_enhancements_protection_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceFeedback2','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (927,'force_discipline_enhancements_protection_04','force_discipline_enhancements_protection_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_enhancements_protection_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceAbsorb2,forceArmor2','private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (928,'force_discipline_enhancements_resistance_01','force_discipline_enhancements','fourByFour',0,0,0,0,0,8,0,'force_discipline_enhancements_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','forceResistBleeding','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (929,'force_discipline_enhancements_resistance_02','force_discipline_enhancements_resistance_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_enhancements_resistance_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','forceResistDisease','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (930,'force_discipline_enhancements_resistance_03','force_discipline_enhancements_resistance_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_enhancements_resistance_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','forceResistPoison','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (931,'force_discipline_enhancements_resistance_04','force_discipline_enhancements_resistance_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_enhancements_resistance_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceResistStates','private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (932,'force_discipline_enhancements_synergy_01','force_discipline_enhancements','fourByFour',0,0,0,0,0,8,0,'force_discipline_enhancements_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ','transferForce','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (933,'force_discipline_enhancements_synergy_02','force_discipline_enhancements_synergy_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_enhancements_synergy_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ','channelForce,forceShield1','private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (934,'force_discipline_enhancements_synergy_03','force_discipline_enhancements_synergy_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_enhancements_synergy_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ','drainForce','private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (935,'force_discipline_enhancements_synergy_04','force_discipline_enhancements_synergy_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_enhancements_synergy_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ','forceMeditate,forceShield2','private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (936,'force_discipline_defender','force_discipline','fourByFour',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','jedi',' ',' ',' ',' ',' ',0,0),
 (937,'force_discipline_defender_novice','force_discipline_defender','fourByFour',0,0,0,0,0,8,0,'force_title_jedi_rank_02',' ','jedi_general',20000,300000,' ',0,' ',' ','jedi',' ',' ','melee_defense=20,ranged_defense=15,force_defense=20,jedi_state_defense=15,jedi_toughness=5,private_jedi_difficulty=50,jedi_force_power_max=200,jedi_force_power_regen=1',' ',' ',0,0),
 (938,'force_discipline_defender_master','force_discipline_defender','fourByFour',0,0,0,0,0,1,0,'force_discipline_defender_melee_defense_04,force_discipline_defender_ranged_defense_04,force_discipline_defender_force_defense_04,force_discipline_defender_preternatural_defense_04',' ','jedi_general',3200000,4000000,' ',0,' ',' ','jedi',' ','avoidIncapacitation','melee_defense=25,ranged_defense=20,force_defense=25,jedi_state_defense=15,jedi_toughness=8,private_jedi_difficulty=200,jedi_force_power_max=500,jedi_force_power_regen=5',' ',' ',0,0),
 (939,'force_discipline_defender_melee_defense_01','force_discipline_defender','fourByFour',0,0,0,0,0,8,0,'force_discipline_defender_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ',' ','melee_defense=5,jedi_toughness=1,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (940,'force_discipline_defender_melee_defense_02','force_discipline_defender_melee_defense_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_defender_melee_defense_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ',' ','melee_defense=10,jedi_toughness=1,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (941,'force_discipline_defender_melee_defense_03','force_discipline_defender_melee_defense_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_defender_melee_defense_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ',' ','melee_defense=15,jedi_toughness=2,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (942,'force_discipline_defender_melee_defense_04','force_discipline_defender_melee_defense_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_defender_melee_defense_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ',' ','melee_defense=20,jedi_toughness=4,private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (943,'force_discipline_defender_ranged_defense_01','force_discipline_defender','fourByFour',0,0,0,0,0,8,0,'force_discipline_defender_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ',' ','ranged_defense=5,jedi_toughness=1,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (944,'force_discipline_defender_ranged_defense_02','force_discipline_defender_ranged_defense_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_defender_ranged_defense_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ',' ','ranged_defense=10,jedi_toughness=1,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (945,'force_discipline_defender_ranged_defense_03','force_discipline_defender_ranged_defense_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_defender_ranged_defense_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ',' ','ranged_defense=10,jedi_toughness=2,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (946,'force_discipline_defender_ranged_defense_04','force_discipline_defender_ranged_defense_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_defender_ranged_defense_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ',' ','ranged_defense=15,jedi_toughness=4,private_jedi_difficulty=100,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (947,'force_discipline_defender_force_defense_01','force_discipline_defender','fourByFour',0,0,0,0,0,8,0,'force_discipline_defender_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ',' ','force_defense=10,jedi_toughness=1,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (948,'force_discipline_defender_force_defense_02','force_discipline_defender_force_defense_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_defender_force_defense_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ',' ','force_defense=10,jedi_toughness=1,private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (949,'force_discipline_defender_force_defense_03','force_discipline_defender_force_defense_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_defender_force_defense_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ',' ','force_defense=15,jedi_toughness=2,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (950,'force_discipline_defender_force_defense_04','force_discipline_defender_force_defense_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_defender_force_defense_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ',' ','force_defense=20,jedi_toughness=4,private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (951,'force_discipline_defender_preternatural_defense_01','force_discipline_defender','fourByFour',0,0,0,0,0,8,0,'force_discipline_defender_novice',' ','jedi_general',200000,600000,' ',0,' ',' ','jedi',' ',' ','jedi_state_defense=5,jedi_toughness=1,private_jedi_difficulty=100,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (952,'force_discipline_defender_preternatural_defense_02','force_discipline_defender_preternatural_defense_01','fourByFour',0,0,0,0,0,6,0,'force_discipline_defender_preternatural_defense_01',' ','jedi_general',400000,1000000,' ',0,' ',' ','jedi',' ',' ','jedi_state_defense=5,jedi_toughness=1,private_jedi_difficulty=125,jedi_force_power_max=100,jedi_force_power_regen=1',' ',' ',0,0),
 (953,'force_discipline_defender_preternatural_defense_03','force_discipline_defender_preternatural_defense_02','fourByFour',0,0,0,0,0,4,0,'force_discipline_defender_preternatural_defense_02',' ','jedi_general',800000,2000000,' ',0,' ',' ','jedi',' ',' ','jedi_state_defense=10,jedi_toughness=2,private_jedi_difficulty=100,jedi_force_power_max=150,jedi_force_power_regen=1',' ',' ',0,0),
 (954,'force_discipline_defender_preternatural_defense_04','force_discipline_defender_preternatural_defense_03','fourByFour',0,0,0,0,0,2,0,'force_discipline_defender_preternatural_defense_03',' ','jedi_general',1600000,4000000,' ',0,' ',' ','jedi',' ',' ','jedi_state_defense=15,jedi_toughness=4,private_jedi_difficulty=125,jedi_force_power_max=175,jedi_force_power_regen=2',' ',' ',0,0),
 (955,'force_rank',' ','fourByFour',1,0,0,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceRankedLight',' ',' ',' ',' ',' ',0,0),
 (956,'force_rank_light','force_rank','pyramid',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceRankedLight',' ',' ',' ',' ',' ',0,0),
 (957,'force_rank_light_novice','force_rank_light','pyramid',0,1,0,0,0,0,0,' ',' ','force_rank_xp',0,15000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=4,force_manipulation_light=5,force_control_light=5',' ',' ',0,0),
 (958,'force_rank_light_master','force_rank_light','pyramid',0,1,0,0,0,0,0,'force_rank_light_rank_10',' ','force_rank_xp',500000,625000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=15,force_manipulation_light=15,force_control_light=20',' ',' ',0,0),
 (959,'force_rank_light_rank_01','force_rank_light','pyramid',0,1,0,0,0,0,0,'force_rank_light_novice',' ','force_rank_xp',10000,25000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=2,force_manipulation_light=3,force_control_light=5',' ',' ',0,0),
 (960,'force_rank_light_rank_02','force_rank_light_rank_01','pyramid',0,0,0,0,0,0,0,'force_rank_light_rank_01',' ','force_rank_xp',20000,37500,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=2,force_manipulation_light=4,force_control_light=5',' ',' ',0,0),
 (961,'force_rank_light_rank_03','force_rank_light_rank_02','pyramid',0,0,0,0,0,0,0,'force_rank_light_rank_02',' ','force_rank_xp',30000,50000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=2,force_manipulation_light=4,force_control_light=5',' ',' ',0,0),
 (962,'force_rank_light_rank_04','force_rank_light_rank_03','pyramid',0,0,0,0,0,0,0,'force_rank_light_rank_03',' ','force_rank_xp',40000,75000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=2,force_manipulation_light=4,force_control_light=5',' ',' ',0,0),
 (963,'force_rank_light_rank_05','force_rank_light_rank_04','pyramid',0,1,0,0,0,0,0,'force_rank_light_rank_04',' ','force_rank_xp',60000,100000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=3,force_manipulation_light=5,force_control_light=10',' ',' ',0,0),
 (964,'force_rank_light_rank_06','force_rank_light_rank_05','pyramid',0,0,0,0,0,0,0,'force_rank_light_rank_05',' ','force_rank_xp',80000,125000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=5,force_manipulation_light=5,force_control_light=10',' ',' ',0,0),
 (965,'force_rank_light_rank_07','force_rank_light_rank_06','pyramid',0,0,0,0,0,0,0,'force_rank_light_rank_06',' ','force_rank_xp',100000,187500,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=5,force_manipulation_light=5,force_control_light=10',' ',' ',0,0),
 (966,'force_rank_light_rank_08','force_rank_light_rank_07','pyramid',0,1,0,0,0,0,0,'force_rank_light_rank_07',' ','force_rank_xp',150000,250000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=10,force_manipulation_light=10,force_control_light=15',' ',' ',0,0),
 (967,'force_rank_light_rank_09','force_rank_light_rank_08','pyramid',0,0,0,0,0,0,0,'force_rank_light_rank_08',' ','force_rank_xp',200000,375000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=10,force_manipulation_light=10,force_control_light=15',' ',' ',0,0),
 (968,'force_rank_light_rank_10','force_rank_light_rank_09','pyramid',0,1,0,0,0,0,0,'force_rank_light_rank_09',' ','force_rank_xp',300000,625000,' ',0,' ',' ','forceRankedLight',' ',' ','force_power_light=15,force_manipulation_light=10,force_control_light=15',' ',' ',0,0),
 (969,'force_rank_dark','force_rank','pyramid',0,0,1,0,0,0,0,' ',' ',' ',0,0,' ',0,' ',' ','forceRankedDark',' ',' ',' ',' ',' ',0,0),
 (970,'force_rank_dark_novice','force_rank_dark','pyramid',0,1,0,0,0,0,0,' ',' ','force_rank_xp',0,15000,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=5,force_manipulation_dark=5,force_control_dark=4',' ',' ',0,0),
 (971,'force_rank_dark_master','force_rank_dark','pyramid',0,1,0,0,0,0,0,'force_rank_dark_rank_10',' ','force_rank_xp',500000,625000,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=20,force_manipulation_dark=15,force_control_dark=15',' ',' ',0,0),
 (972,'force_rank_dark_rank_01','force_rank_dark','pyramid',0,1,0,0,0,0,0,'force_rank_dark_novice',' ','force_rank_xp',10000,25000,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=5,force_manipulation_dark=3,force_control_dark=2',' ',' ',0,0),
 (973,'force_rank_dark_rank_02','force_rank_dark_rank_01','pyramid',0,0,0,0,0,0,0,'force_rank_dark_rank_01',' ','force_rank_xp',20000,37500,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=5,force_manipulation_dark=4,force_control_dark=2',' ',' ',0,0),
 (974,'force_rank_dark_rank_03','force_rank_dark_rank_02','pyramid',0,0,0,0,0,0,0,'force_rank_dark_rank_02',' ','force_rank_xp',30000,50000,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=5,force_manipulation_dark=4,force_control_dark=2',' ',' ',0,0),
 (975,'force_rank_dark_rank_04','force_rank_dark_rank_03','pyramid',0,0,0,0,0,0,0,'force_rank_dark_rank_03',' ','force_rank_xp',40000,75000,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=5,force_manipulation_dark=4,force_control_dark=2',' ',' ',0,0),
 (976,'force_rank_dark_rank_05','force_rank_dark_rank_04','pyramid',0,1,0,0,0,0,0,'force_rank_dark_rank_04',' ','force_rank_xp',60000,100000,' ',0,' ',' ','forceRankedDark',' ',' ','force_power_dark=10,force_manipulation_dark=5,force_control_dark=3',' ',' ',0,0),
 (977,'force_rank_dark_rank_06','force_rank_dark_rank_05','pyramid',0,0,0,0,0,