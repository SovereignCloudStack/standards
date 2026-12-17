---
title: "SCS end-to-end testing: Notes"
type: Supplement
track: IaaS
supplements:
  - scs-0128-v1-e2e-testing.md
---

## Tempest introduction

Tempest is the OpenStack Integration Test Suite. It is a set of integration tests to be run against a live OpenStack cluster. Tempest has batteries of tests for OpenStack API validation, scenarios, and other specific tests useful in validating an OpenStack deployment.

See also:

- [Official documentation](https://docs.openstack.org/tempest/latest/)
- [Current releases (with OpenStack/Python compatibility)](https://docs.openstack.org/tempest/latest/supported_version.html)

## Test cases

SCS conformance tests are expected to be executable without admin privileges (see §2 of
[Regulations for achieving SCS-compatible certification](https://docs.scs.community/standards/scs-0004-v1-achieving-certification#regulations)).
The list of test cases stated in the standard has been curated accordingly.

### Test cases that may be skipped

In general, test cases must not be skipped. However, well-founded exceptions are possible.
What counts as well-founded has to be decided on a case-by-case basis. So far, the following
exceptions have been agreed upon:

- `tempest.api.compute.servers.test_servers.ServersTestJSON.test_create_server_with_admin_password`
  this test only runs when Nova allows instances to be created with an initial admin password,
  which is not used for typical Un\*x VMs with injected ssh keys.
  It may or may not be necessary for certain non-Un\*x use cases; however, it poses a security risk,
  so we think this feature should not be mandatory.

  Note: Windows users could circumvent this feature by switching to cloud-ready images such as
  the [cloudbase.it](https://cloudbase.it/windows-cloud-images/) ones (no endorsement).
- all tests that will be skipped when `image_format_enforcement` is enabled (section
  `image-feature-enabled` in Tempest configuration):

  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_get_image_schema`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_get_images_schema`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_container_format`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_disk_format`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_limit`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_min_max_size`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_size`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_status`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_images_param_visibility`
  - `tempest.api.image.v2.test_images.ListUserImagesTest.test_list_no_params`

Further exceptions may be made in the future.

## How to run Tempest against your cluster

To support you in running Tempest, the SCS community has included it in the
[compliance check image](https://github.com/SovereignCloudStack/standards/pkgs/container/scs-compliance-check).

### Manual approach via docker

First, you need to assemble the necessary configuration files and set up OpenStack resources accordingly.

You can refer to the scs-verify
[tempest.conf](https://gitlab.com/alasca.cloud/focis/experiments/scs-verify/-/blob/devel/templates/scs-0128-tempest-configmap.yaml?ref_type=heads)
and
[accounts.yaml](https://gitlab.com/alasca.cloud/focis/experiments/scs-verify/-/tree/devel?ref_type=heads#scs-0128-tempest-tests)
templates as something to start off from.

The `scs-compliance-check` image contains an initialized Tempest workspace at `/tempest`,
so you can mount your configuration files and run the tempest command there like so:

`docker run --rm -w /tempest --entrypoint tempest -v ./tempest.conf:/tempest/etc/tempest.conf:ro -v ./accounts.yaml:/tempest/accounts.yaml:rw ghcr.io/sovereigncloudstack/scs-compliance-check:main run --serial --load-list /scs-compliance/iaas/scs_0128_e2e_testing/tempest-tests-non-admin.lst | tee scs-0128.log`

The resulting `scs-0128.log` contains all information about passed, skipped or failed test cases the SCS certification body needs to verify your compliance with SCS-0128.

### Via the scs-verify Helm chart

[The scs-verify chart](https://gitlab.com/alasca.cloud/focis/experiments/scs-verify)
allows to quickly set up one-shot or recurring Tempest runs against any cloud you have access to,
not just K8s-based ones.

It provides an [opinionated configuration preset](https://gitlab.com/alasca.cloud/focis/experiments/scs-verify/-/blob/devel/values.yaml)
that aims to work on any SCS-compatible IaaS compliant cloud with minimal user input and setup and does not require admin permissions.
