# Gfarm File System

[lang:Japanese](http://oss-tsukuba.org/software/gfarm)

Gfarm file system is a network shared file system that supports scalable I/O performance in distributed environment. It can federate local disks of network-connected PCs and compute nodes in several clusters.
[[download_button]]

[DOWNLOAD gfarm2fs, etc](https://sourceforge.net/projects/gfarm/files/)

* * *

## Support
Gfarm file system is free software.  Although there are several documents and it is supported via mailing list, here is a list of consultants for people who require professional support.

  * (Japan) NPO Tsukuba OSS Technical Support Center ( [English](http://oss-tsukuba.org/en/) | [Japanese](http://oss-tsukuba.org/) )
  * (Australia) [Libre Solutions Pty Ltd](http://raid6.com.au/)
## Documents

  * [release notes](http://oss-tsukuba.org/gfarm/share/doc/gfarm/RELNOTES)
  * [overview](http://oss-tsukuba.org/gfarm/share/doc/gfarm/OVERVIEW.en)
  * [license](http://oss-tsukuba.org/gfarm/share/doc/gfarm/LICENSE)
  * installation
    * [from source](http://oss-tsukuba.org/gfarm/share/doc/gfarm/INSTALL.en)
    * [from RPM package](http://oss-tsukuba.org/gfarm/share/doc/gfarm/INSTALL.RPM.en)
    * [from Debian package](http://oss-tsukuba.org/gfarm/share/doc/gfarm/INSTALL.Debian.en)
  * setup procedure
    * [creating a Gfarm filesystem](http://oss-tsukuba.org/gfarm/share/doc/gfarm/SETUP.en)
    * [configure active-standby metadata servers](http://oss-tsukuba.org/gfarm/share/doc/gfarm/html/en/user/redundancy-tutorial.html)
    * [creating a Gfarm filesystem with normal user privilege](http://oss-tsukuba.org/gfarm/share/doc/gfarm/SETUP.private.en)
  * [FAQ](http://oss-tsukuba.org/gfarm/share/doc/gfarm/Gfarm-FAQ.en)
  * [known problems](http://oss-tsukuba.org/gfarm/share/doc/gfarm/KNOWN_PROBLEMS.en)
  * [manual pages](http://oss-tsukuba.org/gfarm/share/doc/gfarm/html/)
  * [directory quota](http://oss-tsukuba.org/gfarm/share/doc/gfarm/html/en/user/dirquota.html)
  * [cipher comparison](http://oss-tsukuba.org/gfarm/share/doc/gfarm/html/en/user/cipher-comparison.html)

## Software components

  * [gfarm_v2](https://sourceforge.net/projects/gfarm/files/gfarm_v2/) - Gfarm filesystem servers and CLI clients
  * [gfarm2fs](https://sourceforge.net/projects/gfarm/files/gfarm2fs/) - a Gfarm filesystem client, based on [FUSE](http://fuse.sourceforge.net/)
  * [gfarm_hadoop](https://sourceforge.net/projects/gfarm/files/gfarm_hadoop/) - [Hadoop](https://hadoop.apache.org/) plugin to use Gfarm as Hadoop storage
  * [gfarm_samba](https://sourceforge.net/projects/gfarm/files/gfarm_samba/) - [Samba](https://www.samba.org/) plugin to access a Gfarm filesystem via samba server
  * [gfarm_mpiio](https://sourceforge.net/projects/gfarm/files/gfarm_mpiio/) - Patch to [MPICH](http://www.mpich.org/) and [MVAPICH](http://mvapich.cse.ohio-state.edu/) to access a Gfarm filesystem via MPI-IO
  * [gfarm_gridftp_dsi](https://sourceforge.net/projects/gfarm/files/gfarm_gridftp_dsi/) - [GridFTP](http://toolkit.globus.org/toolkit/docs/latest-stable/gridftp/) server plugin to access a Gfarm filesytem via GridFTP
  * [gfarm_zabbix](https://sourceforge.net/projects/gfarm/files/gfarm_zabbix/) - [Zabbix](http://www.zabbix.com/) plugin to monitor a Gfarm filesystem

## Related Software

  * [WebGfarm](https://github.com/fuyumacha/mod_webgfarm/) - [apache httpd](http://httpd.apache.org/) module to access a Gfarm filesystem via HTTP
  * [Pwrake](http://masa16.github.io/pwrake/) - Parallel workflow extension for [Rake](http://docs.seattlerb.org/rake/)

## Links

  * [Developer Info](DeveloperInfo)
