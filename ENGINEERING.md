# Engineering notes

[Anton Smedberg](https://github.com/antonsmedberg) · [Portfolio](https://antonsmedberg.pages.dev/) · Verified 21 December 2026

## What happens when a tunnel connection drops?

A simulated conveyor bearing sends a temperature and vibration reading. The connection drops before the gateway receives confirmation. The gateway needs to try again, even if the server already saved the sample.

| Component | Responsibility | Decision |
| --- | --- | --- |
| [Sensor · C17](https://github.com/antonsmedberg/MineRelay/blob/e172b995f7f332451820b63e88c15f761eb6eac3/node/frame.c) | Encode the reading | A fixed 28-byte frame avoids dependence on compiler padding. The CRC detects accidental corruption. |
| [MineRelay · Kotlin](https://github.com/antonsmedberg/MineRelay/blob/e172b995f7f332451820b63e88c15f761eb6eac3/docs/design.md) | Preserve unsent readings | A bounded disk queue keeps the original frame until acknowledgement. Conflicts stay available for inspection. |
| [SensorLedger · Java and Spring Boot](https://github.com/antonsmedberg/SensorLedger/blob/f92f9a9e6ec71d45cb21919824683e039bdec345/docs/design.md) | Preserve history | A database key on asset and sequence prevents duplicates. A late reading remains available without rolling back the latest value. |

**[Run the outage demo](https://github.com/antonsmedberg/SensorLedger#run-the-system)** · [See the integration script](https://github.com/antonsmedberg/SensorLedger/blob/f92f9a9e6ec71d45cb21919824683e039bdec345/scripts/run-pair.sh)

The demo stops the backend, queues a sample and attempts an upload. It checks that the same sample survives a new gateway process, reaches the server after reconnection, survives a backend restart and can be replayed. A [separate HTTP test](https://github.com/antonsmedberg/SensorLedger/blob/f92f9a9e6ec71d45cb21919824683e039bdec345/src/test/java/eu/smedberg/sensorledger/ApiTest.java) sends 16 concurrent copies. One creates the row and 15 receive replay acknowledgements.

### Test results

| Suite | Result | Evidence |
| --- | ---: | --- |
| MineRelay | 31 passed | [Gateway tests](https://github.com/antonsmedberg/MineRelay/blob/e172b995f7f332451820b63e88c15f761eb6eac3/src/test/kotlin/eu/smedberg/minerelay/OutboxTest.kt) · [GitHub Actions](https://github.com/antonsmedberg/MineRelay/actions/runs/50793049408) |
| SensorLedger | 16 passed | [Frame tests](https://github.com/antonsmedberg/SensorLedger/blob/f92f9a9e6ec71d45cb21919824683e039bdec345/src/test/java/eu/smedberg/sensorledger/ReadingTest.java) · [GitHub Actions](https://github.com/antonsmedberg/SensorLedger/actions/runs/50793200485) |

All 47 JVM tests passed on both Java 25 and Java 27. The [C test](https://github.com/antonsmedberg/MineRelay/blob/e172b995f7f332451820b63e88c15f761eb6eac3/node/test.c) and the two-application demo are separate checks. Successful main builds deliver executable JARs and checksums through GitHub Actions.

This project uses synthetic readings and a host-compiled C encoder. A field trial would need physical sensors, device identities, operational monitoring and tests under power loss. [Deployment boundaries](https://github.com/antonsmedberg/SensorLedger/blob/f92f9a9e6ec71d45cb21919824683e039bdec345/docs/design.md#deployment-boundaries)

## Three iOS engineering decisions

### DeviceMonitor · Keep local devices visible during an internet outage

When iOS sends internet traffic over cellular, the phone may still reach its Wi-Fi router. [NetworkPathObserver](https://github.com/antonsmedberg/DeviceMonitor/blob/9a6c379984e1171c17b181405defaf022340c75e/DeviceMonitor/Networking/NetworkPathObserver.swift) combines the default, Wi-Fi and Ethernet paths. [Network tests](https://github.com/antonsmedberg/DeviceMonitor/blob/9a6c379984e1171c17b181405defaf022340c75e/DeviceMonitorTests/NetworkBehaviorTests.swift) check that cellular alone never counts as a local connection.

**233 unit tests passed** on the iOS simulator. [CI run](https://github.com/antonsmedberg/DeviceMonitor/actions/runs/48273083422)

### MetalVisualKit · Catch mismatched GPU buffers

[Swift](https://github.com/antonsmedberg/MetalVisualKit/blob/754181647a65c48c2b832262d708432270d83e48/Sources/MetalVisualKit/PointCloud/PointCloudTypes.swift) and [Metal](https://github.com/antonsmedberg/MetalVisualKit/blob/754181647a65c48c2b832262d708432270d83e48/Sources/MetalVisualKit/PointCloud/PointCloudShaders.metal) each describe the point-cloud uniforms. The [layout tests](https://github.com/antonsmedberg/MetalVisualKit/blob/754181647a65c48c2b832262d708432270d83e48/Tests/MetalVisualKitTests/GPUDataLayoutTests.swift) check that the Swift struct keeps a 208-byte stride and 16-byte alignment. This catches accidental changes before they reach the renderer.

**71 tests passed** on the iOS simulator. Physical LiDAR capture and GPU performance require device testing. [CI run](https://github.com/antonsmedberg/MetalVisualKit/actions/runs/50669722257)

### Träffbild · Separate scoring from image detection

The [scoring rule](https://github.com/antonsmedberg/Traffbild/blob/be2f7d3f670cd0ef06df73da005a66883405b699/Packages/TraffbildCore/Sources/TraffbildCore/Scoring.swift) flags a shot for review when its measured edge is within 150 µm of a ring boundary or within twice the estimated uncertainty. [Boundary tests](https://github.com/antonsmedberg/Traffbild/blob/be2f7d3f670cd0ef06df73da005a66883405b699/Packages/TraffbildCore/Tests/TraffbildCoreTests/MicrometreScoringTests.swift) compare 150 and 151 µm so a one-unit change is visible.

**8 focused scoring tests passed.** The broader package run reported [one known image discrepancy](https://github.com/antonsmedberg/Traffbild/blob/be2f7d3f670cd0ef06df73da005a66883405b699/Packages/TraffbildCore/Tests/TraffbildCoreTests/GoldenImageTests.swift). A low-resolution photo placed one centre 0.326 mm from the reference, beyond the 0.300 mm tolerance. The [optional sequence evaluation](https://github.com/antonsmedberg/Traffbild/blob/be2f7d3f670cd0ef06df73da005a66883405b699/Packages/TraffbildCore/Tests/TraffbildCoreTests/SequenceTrackerTests.swift) was skipped because the optional `TRAFFBILD_SEQUENCES` path was unset. [CI run](https://github.com/antonsmedberg/Traffbild/actions/runs/48274084526)

## Reproduce the local Swift checks

The results above came from the linked source revisions with Xcode 27.3, Swift 6.4.4 and an iOS 27.2 simulator. The CI links show separate runs at those revisions. Set `SIMULATOR_ID` to an available simulator ID and run each command from the corresponding repository root.

```sh
# DeviceMonitor
xcodebuild test -project DeviceMonitor.xcodeproj -scheme DeviceMonitor \
  -destination "platform=iOS Simulator,id=$SIMULATOR_ID" \
  -only-testing:DeviceMonitorTests -parallel-testing-enabled NO CODE_SIGNING_ALLOWED=NO

# MetalVisualKit
xcodebuild test -scheme MetalVisualKit -destination "platform=iOS Simulator,id=$SIMULATOR_ID" \
  -parallel-testing-enabled NO CODE_SIGNING_ALLOWED=NO

# Träffbild
swift test --package-path Packages/TraffbildCore --filter MicrometreScoringTests
swift test --package-path Packages/TraffbildCore
```
