
- Time

定义：表示时间信息，包括帧时间、固定时间步长等。

用途：用于处理时间相关的逻辑，如动画、物理模拟等。

```
fn example_system(time: Res<Time>) {
    let delta = time.delta_seconds();
    println!("Delta time: {}", delta);
}
```

- Input<KeyCode>

定义：表示键盘输入状态。

用途：用于处理键盘输入，如玩家控制等。

```
fn example_system(input: Res<Input<KeyCode>>) {
    if input.pressed(KeyCode::A) {
        println!("A key is pressed");
    }
}
```

- Assets<T>

定义：表示资源管理器，用于加载和管理不同类型的资源。

用途：用于加载和管理纹理、网格、材质、音频等资源。

常见类型：
* `Assets<Texture>`：管理二维纹理。
* `Assets<Mesh>`：管理三维网格。
* `Assets<StandardMaterial>`：管理标准材质。
* `Assets<TextureAtlas>`：管理纹理图集。
* `Assets<Font>`：管理字体。
* `Assets<AudioSource>`：管理音频资源。
* `Assets<Image>`：管理图像资源。
* `Assets<Shader>`：管理着色器。
* `Assets<Scene>`：管理场景。
* `Assets<SkinnedMesh>`：管理带骨骼的网格。
* `Assets<SkinnedMeshInverseBindposes>`：管理带骨骼网格的逆绑定姿势。
* `Assets<SkinnedMeshIgnoresTransform>`：管理带骨骼网格的忽略变换。
* `Assets<Material>`：管理自定义材质。
* `Assets<TextureAtlasSprite>`：管理纹理图集精灵。
* `Assets<UiImage>`：管理 UI 图像。
* `Assets<UiTextureAtlas>`：管理 UI 纹理图集。
* `Assets<UiTextureAtlasSprite>`：管理 UI 纹理图集精灵。

```
fn example_system(mut commands: Commands, asset_server: Res<AssetServer>, mut textures: ResMut<Assets<Texture>>) {
    let texture_handle = asset_server.load("textures/player.png");
    let texture = textures.get_mut(texture_handle).unwrap();
    // 修改纹理属性
}
```

- Events<T>

定义：表示事件管理器，用于处理事件。

用途：用于在系统之间传递消息，如玩家输入、碰撞检测等。


```
#[derive(Debug, Clone)]
struct MyEvent {
    data: i32,
}

fn example_system(mut events: EventReader<MyEvent>, mut writer: EventWriter<MyEvent>) {
    for event in events.iter() {
        println!("Received event: {:?}", event);
    }
    writer.send(MyEvent { data: 42 });
}
```

- Windows

定义：表示窗口管理器，用于管理窗口状态。

用途：用于获取和设置窗口的大小、位置、标题等。

```
fn example_system(windows: Res<Windows>) {
    let window = windows.get_primary().unwrap();
    let width = window.width();
    let height = window.height();
    println!("Window size: {}x{}", width, height);
}
```

- State<T>

定义：表示状态管理器，用于管理游戏状态。

用途：用于在不同游戏状态之间切换，如菜单、游戏、暂停等。

```
#[derive(Debug, Clone, Eq, PartialEq, Hash)]
enum GameState {
    Menu,
    Playing,
    Paused,
}

fn example_system(mut state: ResMut<State<GameState>>) {
    if /* some condition */ {
        state.set(GameState::Paused).unwrap();
    }
}
```

- AppExit

定义：表示应用程序退出事件。

用途：用于处理应用程序的退出逻辑。

```
fn example_system(mut app_exit_events: EventWriter<AppExit>) {
    if /* some condition */ {
        app_exit_events.send(AppExit);
    }
}
```

- World

定义：表示世界，用于存储实体、组件和资源。

用途：用于访问和修改游戏状态。

```
fn example_system(world: &mut World) {
    // 访问和修改世界中的实体和组件
}
```