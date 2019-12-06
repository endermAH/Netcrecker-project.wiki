## Dir `./roles`
Contains ansible roles:
* `java_apt_install` - install java using apt
* `java_http_install` - install java from oracle website
* `tomcat_install` - install Tomcat 
* `wildfly_install` - install WildFly
* `jenkins_install` - install Jenkins to Tomcat
* `configure_jenkins` - configuring Jenkins
* `liferay_download_files` - download files for Liferay 
* `liferay_install` - install_liferay to WildFly
* `liferay_deploy` - deploy liferay
* `psql_install` - install and configure PostgreSQL

## Dir `./logs`
Container for log files
* `terraform_destroy.log` - `terraform destroy` logs 
* `terraform_apply.log` - `terraform apply` logs 
* `dependencies.log` - dependencies installation logs

## Dir `./terraform`
Contains terrafom init files and deployment info
* `droplet1.tf` - configurations for PostgreSQL VM
* `droplet2.tf` - configurations for Jenkins VM
* `droplet3.tf` - configurations for Liferay VM
* `provider.tf` - terraform provider configuration
* `parse_ip.py` - script for getting VM ip's
* `ter_log.sh` - terraform credentials