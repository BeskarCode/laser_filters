# laser_filters, with a filter for near reflections

This is a fork of [ros-perception/laser_filters](https://github.com/ros-perception/laser_filters) (branch `rolling`).
Everything in the original package is still here and works the same. The fork adds one filter,
`laser_filters/LaserScanReflectionFilter`.

For ROS 2 Jazzy use the branch [`reflection-filter`](https://github.com/BeskarCode/laser_filters/tree/reflection-filter):
it is the same filter, and the results below were measured with it.

## The problem

Our robot is a full-size R2-D2 with an RPLIDAR C1 on its front foot. On its first drives it kept stopping in front of
nothing: the lidar returned a few weak points at less than 70 cm that were only reflections.

The intensity filter removes them, but distant walls also come back weak, so it removes those too. The speckle filter
looks at the neighbours of a point, so thin real things go with the reflections.

## What this filter does

It removes a point only if it is **near, weak and narrow, all three**. In a chain of filters, a point is gone as soon as
any of them removes it, so this cannot be done by combining the existing ones.

If you give it a fixed frame (`odom`, for example), it also uses the movement of the robot. A thin dark chair leg stays
at the same place in the room when the robot moves. A reflection travels with it. So a point that earlier scans saw at
the same place from somewhere else is kept. This rule only gives points back, it never removes more.

```yaml
scan_to_scan_filter_chain:
  ros__parameters:
    filter1:
      name: reflections
      type: laser_filters/LaserScanReflectionFilter
      params:
        max_intensity: 6.0   # depends on your lidar, there is no default
        max_range: 0.7
        fixed_frame: odom    # optional
```

| Parameter | Default | What it is |
|---|---|---|
| `max_intensity` | none, must be set | Echoes above this are never removed |
| `max_range` | 0.7 m | Nothing farther than this is removed |
| `max_width` | 0.03 m | A weak thing narrower than this is a reflection |
| `sure_width` | 0.08 m | A weak thing at least this wide is always kept |
| `min_scans` | 3 | Between both widths, it is kept once it has stayed at the same place this many scans |
| `fixed_frame` | empty | Frame for the check with the movement of the robot. Empty: the scans alone |
| `memory` | 5.0 s | How long earlier scans are kept |
| `min_motion` | 0.10 m | How far the lidar must have moved for an earlier scan to count |

Removed points are set to NaN, like in the other filters. The settings are read when the node starts.

## Results

31 recordings of the robot, 10,336 scans. Every scan went through the real node, and our navigation ran again with the
result of each filter.

| Filter | Times the robot brakes | Real things lost, under 0.7 m | Removed beyond 0.7 m |
|---|---|---|---|
| None | 746 | 0 % | 0 % |
| Speckle, best settings we found | 151 | 21.5 % | 0 % |
| Intensity, threshold 6 | 48 | 0.9 % | 23.5 % |
| Intensity, threshold 4 | 50 | 0.7 % | 15.4 % |
| Reflection, scans alone | 52 | 0.9 % | 0 % |
| **Reflection, with `fixed_frame`** | **53** | **0.6 %** | **0 %** |

A "real thing" is something the lidar saw again at the same place from another position, decided without looking at the
intensity or the width. There were about 4,900.

On a PC at 10 scans per second, the node takes about 0.6 ms of CPU per scan with the scans alone and about 1 ms with
`fixed_frame`. With the intensity filter it takes 0.65 ms.

## Limits

- Tested with one lidar model, the RPLIDAR C1.
- On the real robot it has worked very well: the same logic, inside our own navigation, drove it outdoors on two days,
  over several runs. This node itself has only been run on recordings.
- It needs a lidar that gives intensities. Without them, nothing is removed.
- A reflection that is wide or strong is not removed.

## Licence

BSD, the same as the original. All the credit for the package goes to its authors.
