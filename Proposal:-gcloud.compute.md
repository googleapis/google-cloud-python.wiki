# gcloud.compute design

## Resources

### Tier 1 resources

- Disk
- Instance
- Image
- Project
- Zone

### Tier 2 resources

- Address
- Firewall
- ForwardingRule
- HttpHealthCheck
- Network
- Region
- Route
- Snapshot
- TargetInstance
- TargetPool

### Tier 3 resources
- GlobalOperation
- MachineType
- RegionOperation
- ZoneOperation

## Classes we should create

## Common tasks

## Generic operation handling

    >>> compute.create_disk('my-disk', size=10)
    >>> <Operation:...>

Operation can be awaited for sync

    >>> compute.create_disk('my-disk', size=10).wait()
    >>> <Disk:...>

Or connect a callback

    >>> compute.create_disk('my-disk', size=10).addCallback(print)
    >>> <Operation:...>
    >>> # Some time passes, your app can do other things.
    <Disk:...>

## Client-side error checking

## Questions

## References