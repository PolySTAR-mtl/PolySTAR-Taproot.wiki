# What is this page for?
Since some branches were deleted without being merged to master, their changes were resumed here to redo them if needed.

## Barrel heat adjustment
- A method `checkHeat` was added to the FeederSubsystem that checked if `turretData->heat17ID1 + FEEDER_HEAT_INCREASE_17MM > turretData.heatLimit17ID1`
  - `checkHeat` setted the attribute `isOverheating` to `true` in that case.
  - the condition is adapted to the type of turret (`heat17ID1`, `heat17ID2` or `heat42`)
- `isOverheating` is reseted to false if `currentHeat <= (heatLimit / 2)`
- `FeederFeedCommand::isFinished()` returned `isOverheating`

## Chassis and flywheel dynamic adjustment
- There was a method to check if `chassisData.power > chassisData.powerConsumptionLimit - POWER_DELTA` where `POWER_DELTA` allows us to have a margin with `chassisData.powerConsumptionLimit`
  - In that case, the target outputs for chassis would be multiplied by the reduction factor `powerReductionFactor = powerConsumptionThreshold / chassisData.power`
- A similar method was added to the `FlywheelSubsystem` that used `turretData.bulletSpeed > turretData.barrelSpeedLimit17ID1` as the condition to know if the speed limit was exceeded
  - In that case, the flywheel target output would be multiplied by the reduction factor `turretData.barrelSpeedLimit17ID1 / turretData.bulletSpeed`

## DebugSubsystem
- Subsystem that sent by UART the following information:
  - Robot level
  - Max barrel speed (`robotData.turret.barrelSpeedLimit17ID1*100`)
  - Last bullet speed (`robotData.turret.bulletSpeed*100`)
  - Chassis power (`robotData.chassis.powerConsumptionLimit*100` and `robotData.chassis.power*100`)