- 实体（Entity）

  定义：实体是游戏世界中的基本单位，可以表示游戏中的任何对象，如角色、物品、UI 元素等。

  用途：实体本身没有属性，但可以通过添加组件来定义其属性和行为。

- 组件（Component）

  定义：组件是附加到实体上的数据结构，用于描述实体的属性和状态。

  用途：通过组合不同的组件，可以构建复杂的游戏对象。例如，一个角色实体可以有 Transform、Sprite、Health 等组件。

- 资源（Resource）

  定义：资源是全局共享的数据，可以在多个系统之间访问和修改。

  用途：资源用于存储游戏状态、配置、输入等全局信息。例如，Time 资源用于获取时间信息，Assets 资源用于管理资源。

- 系统（System）

  定义：系统是执行特定任务的函数，通常用于更新游戏状态、处理输入、渲染等。

  用途：系统通过访问和修改实体的组件和资源来实现游戏逻辑。系统可以并行执行，提高性能。

- 事件（Event）

  定义：事件是用于在系统之间传递消息的机制。

  用途：事件用于处理游戏中的异步事件，如玩家输入、碰撞检测等。通过事件，系统可以响应特定的事件并执行相应的逻辑。

- App

  定义：App 是 Bevy 的主入口点，用于配置和启动游戏。

  用途：通过 App，你可以添加插件、系统、资源等，构建游戏的各个部分。

- 插件（Plugin）

  定义：插件是用于扩展 App 功能的模块，可以包含系统、资源、事件等。

  用途：插件用于组织和复用代码，例如 RenderPlugin 用于处理渲染，InputPlugin 用于处理输入。

- 世界（World）

  定义：World 是 Bevy 的核心数据结构，用于存储实体、组件和资源。

  用途：World 提供了对实体和组件的访问和修改功能，是游戏状态的中心存储。

- 调度器（Scheduler）

  定义：Scheduler 是 Bevy 的任务调度器，用于管理和执行系统。

  用途：Scheduler 确保系统按正确的顺序并行或顺序执行，提高性能和可预测性。

示例

```
use bevy::prelude::*;

// 定义一个简单的组件Player 用于标记玩家实体
#[derive(Component)]
struct Player;

// 定义一个简单的系统
// 用于处理玩家的移动。它通过访问 Input<KeyCode> 资源和 Transform 组件来更新玩家的位置。
fn player_movement(
    keyboard_input: Res<Input<KeyCode>>,
    mut query: Query<&mut Transform, With<Player>>,
) {
    for mut transform in &mut query {
        if keyboard_input.pressed(KeyCode::Up) {
            transform.translation.y += 1.0;
        }
        if keyboard_input.pressed(KeyCode::Down) {
            transform.translation.y -= 1.0;
        }
        if keyboard_input.pressed(KeyCode::Left) {
            transform.translation.x -= 1.0;
        }
        if keyboard_input.pressed(KeyCode::Right) {
            transform.translation.x += 1.0;
        }
    }
}

fn main() {
    // 创建一个新的应用
    App::new()
        .add_plugins(DefaultPlugins) // 添加默认插件, 包括渲染、输入等
        .add_system(player_movement) // 添加player_movement系统
        .add_startup_system(setup)   // 添加setup启动系统,用于初始化游戏状态
        .run();
}

// 启动系统，用于初始化游戏状态
// setup 系统用于创建玩家实体和相机实体。玩家实体包含 Player 组件和 SpriteBundle 组件，相机实体使用 Camera2dBundle
fn setup(mut commands: Commands, asset_server: Res<AssetServer>) {
    // 创建一个玩家实体
    commands.spawn((
        Player,
        SpriteBundle {
            texture: asset_server.load("textures/player.png"),
            transform: Transform::from_xyz(0.0, 0.0, 0.0),
            ..default()
        },
    ));

    // 创建一个相机实体
    commands.spawn(Camera2d);
}
```