# Unreleased

# 2.1.1

* Point `template_url` at Consul Democracy on AWS by FOSSonCloud 2.1.1 (Consul Democracy v2.6.1 unchanged): Rails credential files on the instance are no longer world-readable, the AMI is rebuilt with current Debian 13 security updates, and oe-patterns-cdk-common is 4.11.0 (the ASG system log group now keeps events for 90 days instead of 2 years). See the pattern repo CHANGELOG for details
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv211`, which the module leaves at its default)

# 2.1.0

* Point `template_url` at Consul Democracy on AWS by FOSSonCloud 2.1.0 (Consul Democracy v2.6.1)
* The pattern AMI is now Debian 13 (trixie) instead of Ubuntu 24.04; the SSH user for `asg_key_name` is now `admin` (was `ubuntu`)
* The Aurora PostgreSQL engine moves from 15.13 to 15.19 (in-place upgrade on stack update; plan a maintenance window)
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv210`, which the module leaves at its default)
* Tests: use the current test-account ACM certificate

# 2.0.1

* Point `template_url` at Consul Democracy on AWS by FOSSonCloud 2.0.1 (Consul Democracy v2.5.1)

# 2.0.0

* Initial module development against Consul Democracy on AWS by FOSSonCloud 2.0.0 (Consul Democracy v2.5.0)
