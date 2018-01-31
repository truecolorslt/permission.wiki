CREATE TABLE `t_department` (
  `did` varchar(36) NOT NULL,
  `dname` varchar(200) DEFAULT NULL,
  `dcode` varchar(50) DEFAULT NULL,
  `pdid` varchar(36) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(11) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`did`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `t_dict` (
  `did` varchar(36) NOT NULL,
  `pdid` varchar(36) DEFAULT NULL,
  `dcode` varchar(40) DEFAULT NULL,
  `dname` varchar(50) DEFAULT NULL,
  `dkey` varchar(50) DEFAULT NULL,
  `dvalue` varchar(100) DEFAULT NULL,
  `dsort` int(11) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(11) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`did`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `t_function` (
  `fid` varchar(36) NOT NULL,
  `fname` varchar(100) DEFAULT NULL,
  `fcode` varchar(100) DEFAULT NULL,
  `pfid` varchar(36) DEFAULT NULL,
  `frelation` varchar(200) DEFAULT NULL,
  `fsort` int(11) DEFAULT NULL,
  `ficon` varchar(50) DEFAULT NULL,
  `furl` varchar(200) DEFAULT NULL,
  `ftarget` varchar(50) DEFAULT NULL,
  `is_menu` int(1) DEFAULT NULL,
  `is_expand` int(1) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(1) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`fid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `t_role` (
  `rid` varchar(36) NOT NULL,
  `rname` varchar(100) DEFAULT NULL,
  `rcode` varchar(20) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(11) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`rid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


CREATE TABLE `t_role_function` (
  `rfid` varchar(36) NOT NULL,
  `fid` varchar(36) DEFAULT NULL,
  `rid` varchar(36) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(11) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`rfid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


CREATE TABLE `t_user` (
  `uid` varchar(36) NOT NULL,
  `username` varchar(100) DEFAULT NULL,
  `password` varchar(50) DEFAULT NULL,
  `real_name` varchar(100) DEFAULT NULL,
  `nick_name` varchar(100) DEFAULT NULL,
  `sex` varchar(1) DEFAULT NULL,
  `did` varchar(36) DEFAULT NULL,
  `dname` varchar(100) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(11) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`uid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `t_user_role` (
  `urid` varchar(36) NOT NULL,
  `rid` varchar(36) DEFAULT NULL,
  `uid` varchar(36) DEFAULT NULL,
  `remark` varchar(200) DEFAULT NULL,
  `created_time` datetime NOT NULL,
  `creator` varchar(36) DEFAULT NULL,
  `modified_time` datetime DEFAULT NULL,
  `modifier` varchar(36) DEFAULT NULL,
  `is_delete` int(11) NOT NULL DEFAULT '0',
  `version` int(11) NOT NULL DEFAULT '1',
  PRIMARY KEY (`urid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
