# exercise_player_3d_data

Companion dataset repository for the [`lerpof/exercise_player_3d`](https://github.com/lerpof/exercise_player_3d) Flutter package.

This repository hosts the full MIT-licensed 3D exercise dataset (680 exercises in male and female variants, `TTF1` binary format) outside the Dart package so `exercise_player_3d` stays small and well within pub.dev archive limits.

## Repository Layout

```text
data/
├── catalog.json       # Exercise catalog metadata (680 exercises)
├── clips/             # 1,360 TTF1 binary animation clips (<id>-<sex>.bin)
├── equipment/         # 1,604 equipment meshes (.json/.bin) + gym3d-LICENSE.txt
├── rigs/              # 16 shared body rigs (.json/.bin)
└── skins/             # Grayscale body skin textures (female.jpg, male.jpg)
```

## Usage with `exercise_player_3d`

### Stream over HTTP (`RemoteExerciseDataSource`)

Point `RemoteExerciseDataSource.baseUrl` to the `data/` directory on `main` or a pinned release tag (recommended for production):

```dart
import 'package:exercise_player_3d/exercise_player_3d.dart';

final dataSource = RemoteExerciseDataSource.baseUrl(
  Uri.parse(
    'https://raw.githubusercontent.com/lerpof/exercise_player_3d_data/v1.0.0/data/',
  ),
  // Optional: pass cacheDir for atomic on-disk caching.
);
```

For production traffic at scale, mirror `data/` to your own CDN or object storage bucket (S3, Cloudflare R2, GCS, or Firebase Storage) rather than serving end-user traffic directly from GitHub Raw.

### Pull a Local Subset (`dataset` CLI)

Use the `exercise_player_3d` CLI to download specific exercises (automatically resolving their required rigs, equipment, skins, filtered `catalog.json`, and license notices) or the full dataset:

```bash
# Fetch a minimal subset for bundling in Flutter assets
dart run exercise_player_3d:dataset fetch \
  --exercises barbell-bench-press,push-up,dumbbell-curl \
  --out assets/exercises

# Or fetch all 680 exercises
dart run exercise_player_3d:dataset fetch --all --out data
```

## License & Attribution

- **Dataset & `TTF1` assets**: [MIT License](LICENSE), mirrored from [`cihataykas/talktofit-3d-exercises`](https://github.com/cihataykas/talktofit-3d-exercises) (`Copyright (c) 2026 Mustafa Cihat Aykaş`).
- **Gym machines & benches (`data/equipment/gym-*`)**: Derived from [`devteamdrew/gym3d`](https://github.com/devteamdrew/gym3d), [MIT License](data/equipment/gym3d-LICENSE.txt) (`Copyright (c) 2026 devteamdrew`). If you ship or redistribute any `gym-*` files, you must retain [`data/equipment/gym3d-LICENSE.txt`](data/equipment/gym3d-LICENSE.txt) alongside them (for example, in your app's license disclosures).
- **Trademark exclusion**: The TalktoFit name and logo are excluded and are not covered by the MIT License.
