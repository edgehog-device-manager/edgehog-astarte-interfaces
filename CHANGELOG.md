# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- Added `io.edgehog.devicemanager.apps.AvailableNetworkOptions` interface
- Added `io.edgehog.devicemanager.apps.AvailableSecretRefs` interface
- Added `io.edgehog.devicemanager.apps.AvailableSecrets` interface
- Added `io.edgehog.devicemanager.apps.ContainerEvent` interface
- Added `io.edgehog.devicemanager.apps.CreateNetworkOptionsRequest` interface
- Added `io.edgehog.devicemanager.apps.CreateSecretRefRequest` interface
- Added `io.edgehog.devicemanager.apps.CreateSecretRequest` interface
- Added `io.edgehog.devicemanager.apps.EnvFileEvent` interface
- Added `io.edgehog.devicemanager.apps.FileBindEvent` interface
- Added `io.edgehog.devicemanager.apps.ImageEvent` interface
- Added `io.edgehog.devicemanager.apps.NetworkEvent` interface
- Added `io.edgehog.devicemanager.apps.VolumeEvent` interface
- Added `io.edgehog.devicemanager.apps.resources.ContainerResources` interface
- Added `io.edgehog.devicemanager.apps.resources.UpdateContainerResources` interface
- Added `io.edgehog.devicemanager.apps.resources.UpdateResponse` interface
- Added `io.edgehog.devicemanager.storage.MoveFile` interface
- Added `io.edgehog.devicemanager.apps.AvailableImagePolicies` interface
- Added `io.edgehog.devicemanager.apps.AvailablePublicKeys` interface
- Added `io.edgehog.devicemanager.apps.ImagePolicy` interface
- Added `io.edgehog.devicemanager.apps.ImagePolicyEvent` interface
- Added `io.edgehog.devicemanager.PublicKey` interface
- Added `io.edgehog.devicemanager.apps.PublicKeyEvent` interface

### Changed

- Add image pull policy to CreateImageRequest
- Add more information to AvailableContainers
- Add more information to AvailableImages
- Add more information to AvailableNetworks
- Add `usagePercentage` endpoint to `io.edgehog.devicemanager.apps.stats.ContainerCpu` and `io.edgehog.devicemanager.apps.stats.ContainerMemory`
- Add IPAM configuration to `io.edgehog.devicemanager.apps.CreateNetworkRequest`

## [0.12.2] - 2026-12-04

### Others 

- Forward port release v0.11.1

## [0.11.1] - 2026-12-03

### Changed

- Add `retention` field to `io.edgehog.devicemanager.fileTransfer.Response` interface
- Add `retention` field to `io.edgehog.devicemanager.OTAEvent` interface
- Add `retention` field to `io.edgehog.devicemanager.storage.Response` interface

## [0.12.1] - 2026-10-29
### Fix
- added missing `io.edgehog.devicemanager.apps.CreateDeviceRequest.v0` interface

## [0.12.0] - 2026-10-23
### Added
- added `io.edgehog.devicemanager.apps.EnvFiles` interface
- added `io.edgehog.devicemanager.apps.FileBinds` interface

### Changed
- Restructure the project to keep all the major interface versions under `majors/`
- Allow destination store to receive file names 
- StorageUsage: change parameter and add fields
- CreateContainerRequest: add multiple files to the container request

## [0.11.0] - 2026-07-30
### Added
- Add `addInfo` endpoint to `io.edgehog.devicemanager.apps.DeploymentEvent` interface
- Add file transfer and storage interfaces
- Add Container Device Interfaces for CreateContainerRequest


## [0.10.0] - 2025-12-09
### Added
- added `io.edgehog.devicemanager.apps.AvailableContainers` interface
- added `io.edgehog.devicemanager.apps.AvailableDeployments` interface
- added `io.edgehog.devicemanager.apps.AvailableDeviceMappings` interface
- added `io.edgehog.devicemanager.apps.AvailableImages` interface
- added `io.edgehog.devicemanager.apps.AvailableNetworks` interface
- added `io.edgehog.devicemanager.apps.AvailableVolumes` interface
- added `io.edgehog.devicemanager.apps.CreateContainerRequest` interface
- added `io.edgehog.devicemanager.apps.CreateDeploymentRequest` interface
- added `io.edgehog.devicemanager.apps.CreateDeviceMappingRequest` interface
- added `io.edgehog.devicemanager.apps.CreateImageRequest` interface
- added `io.edgehog.devicemanager.apps.CreateNetworkRequest` interface
- added `io.edgehog.devicemanager.apps.CreateVolumeRequest` interface
- added `io.edgehog.devicemanager.apps.DeploymentCommand` interface
- added `io.edgehog.devicemanager.apps.DeploymentEvent` interface
- added `io.edgehog.devicemanager.apps.DeploymentUpdate` interface
- added `io.edgehog.devicemanager.apps.stats.ContainerBlkio` interface
- added `io.edgehog.devicemanager.apps.stats.ContainerCpu` interface
- added `io.edgehog.devicemanager.apps.stats.ContainerMemoryStats` interface
- added `io.edgehog.devicemanager.apps.stats.ContainerMemory` interface
- added `io.edgehog.devicemanager.apps.stats.ContainerNetworks` interface
- added `io.edgehog.devicemanager.apps.stats.ContainerProcesses` interface
- added `io.edgehog.devicemanager.apps.stats.VolumeUsage` interface

## [0.8.0] - 2024-04-19
### Added
- Add `io.edgehog.devicemanager.ForwarderSessionRequest` and
  `io.edgehog.devicemanager.ForwarderSessionState` interfaces

## [0.7.0] - 2023-06-21
### Added
- Add `operation` endpoint to `io.edgehog.devicemanager.OTARequest` interface
  ([#52](https://github.com/edgehog-device-manager/edgehog-astarte-interfaces/issues/52)).
- Add `io.edgehog.devicemanager.OTAEvent` interface
  ([#54](https://github.com/edgehog-device-manager/edgehog-astarte-interfaces/issues/54),
  [#55](https://github.com/edgehog-device-manager/edgehog-astarte-interfaces/issues/55)).

### Changed
- Bump `io.edgehog.devicemanager.OTARequest` to 1.0 changing endpoints reliability to `unreliable`
  ([#51](https://github.com/edgehog-device-manager/edgehog-astarte-interfaces/issues/51)).

### Removed
- Remove `io.edgehog.devicemanager.OTAResponse` interface
  ([#56](https://github.com/edgehog-device-manager/edgehog-astarte-interfaces/issues/56)).


## [0.5.2] - 2022-06-22

## [0.5.1] - 2022-06-01
### Added
- Add `connected` boolean endpoint to `WiFiScanResults` interface.
- Increase `io.edgehog.devicemanager.WiFiScanResults` version number to `v0.2`.

## [0.5.0] - 2022-03-22
### Added
- Initial Edgehog release
