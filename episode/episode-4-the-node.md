
# Episode 4: The Node / El Nodo

> *"Five channels. One wristband. One robot." / "Cinco canales. Un brazalete. Un robot."*

---

## 🎥 Watch the Short

<div align="center">
  
### English Version
<a href="https://youtube.com/shorts/SHORT_VIDEO_ID_EN">
  <img src="https://img.youtube.com/vi/SHORT_VIDEO_ID_EN/maxresdefault.jpg" alt="Vambrace Adventure - Episode 4: The Node (English)" width="45%">
</a>

### Versión en Español
<a href="https://youtube.com/shorts/SHORT_VIDEO_ID_ES">
  <img src="https://img.youtube.com/vi/SHORT_VIDEO_ID_ES/maxresdefault.jpg" alt="Vambrace Adventure - Episode 4: El Nodo (Español)" width="45%">
</a>

<br><br>
<strong>▶️ <a href="https://youtube.com/shorts/SHORT_VIDEO_ID_EN">Watch in English</a></strong> | <strong>▶️ <a href="https://youtube.com/shorts/SHORT_VIDEO_ID_ES">Ver en Español</a></strong>

</div>

---

## 📖 Episode Description

The team has the components, the topics, and the plan — now it's time to write the first real piece of the vambrace: **the node**. Danna wonders if that tiny thing — the ESP32 — is really enough to talk to ORION. Felipe confirms it is, and that they'll use the tools from the previous episode to write the code. David asks what the logic behind it all looks like, which sends Felipe on a quick tour through `vambrace_app`, `vambrace_config`, and `vambrace_ros`. Danna then asks the real question: is ORION moving yet? ORION cuts in — he's receiving data, but it's all zeros for now, and he's patiently waiting for Felipe to fix that next episode.

---

## 🎨 Episode Highlights

<div align="center">
  <img src="https://raw.githubusercontent.com/USERNAME/REPO/main/docs/images/episodes/ep4-illustration.png" alt="Episode 4 Illustration" width="80%">
  <p><em>The vambrace node as a 5-channel radio station — one transmitter, five simultaneous broadcasts to ORION.</em></p>
</div>

---

## 💡 Lessons & Learnings

### Key Concept: The Three-Layer Architecture

The vambrace code is split into three deliberate layers, each answering a different question:

| Layer | File | Question it answers |
|---|---|---|
| **Logic** | `vambrace_app` | *What do we want to tell ORION?* |
| **Addressing** | `vambrace_config` | *Where does each message go?* |
| **Transport** | `vambrace_ros` | *How does the message actually travel?* |

This separation matters: `vambrace_app` knows nothing about ROS. It only knows that a velocity, an arm position, an emotion, and a speech command exist. That means as the project grows — new sensors, new transport methods — the core logic doesn't need to change.

### What We Learned

- **Separation of concerns pays off early:** Keeping app logic away from ROS plumbing makes testing and iteration much easier, even on embedded systems.
- **The node loop is simple by design:** `publish → spin → delay` is the entire heartbeat of the vambrace. Everything else hangs off that rhythm.
- **Values exist, sensors don't — yet:** `TeleoperationCmd` holds velocity, arm positions, emotion, and speech — but right now all values are zero. The structure is ready; the inputs aren't wired in yet. That's the next episode.

---

## 🔬 Micro-ROS Under the Hood

> *This section is for those who want to go a bit deeper into how micro-ROS works on the ESP32 — no prior ROS embedded experience needed.*

### From `rclcpp` to `rclc` — A Change of Philosophy

If you've written ROS 2 nodes before, you're probably familiar with `rclcpp` — the C++ client library that handles nodes, publishers, and subscriptions with a clean object-oriented API. On a microcontroller, that luxury disappears. There's no heap allocator, no exceptions, no STL. Enter **`rclc`**: the C client library for ROS 2, designed specifically for resource-constrained systems.

| `rclcpp` (full ROS 2) | `rclc` (micro-ROS) |
|---|---|
| Object-oriented API | Procedural C API |
| Dynamic memory, STL | Static buffers, manual allocation |
| `Node`, `Publisher` as classes | `rcl_node_t`, `rcl_publisher_t` as structs |
| `spin()` managed by executor class | `rclc_executor_spin_some()` called manually |
| Exceptions for error handling | Return codes checked manually |

The mental model shifts from *"I create objects that manage themselves"* to *"I initialize structs and I am responsible for everything."*

---

### The Core Structs — What Each One Does

```cpp
rcl_node_t node;           // The node itself — its identity on the ROS 2 graph
rclc_support_t support;    // Bootstrap context: ROS clock, init options, context
rcl_allocator_t allocator; // Memory strategy — who allocates and frees memory
rclc_executor_t executor;  // The spin loop manager — processes callbacks when called
```

- **`allocator`** is the budget — defines how memory is acquired and released. `rcl_get_default_allocator()` gives a safe default.
- **`support`** is the infrastructure — wraps the ROS 2 context. Must be initialized before anything else.
- **`node`** is the station itself — it gets a name (`orion_vambrace_node`) and lives on the ROS 2 graph.
- **`executor`** is the broadcast scheduler — knows which callbacks are pending and runs them when you call `spin_some()`.

---

### Initialization Flow

The order of initialization is strict and meaningful:

```
1. allocator  ←  rcl_get_default_allocator()
2. support    ←  rclc_support_init(&support, 0, nullptr, &allocator)
3. node       ←  rclc_node_init_default(&node, "orion_vambrace_node", "", &support)
4. publishers ←  rclc_publisher_init_default(&pub_*, &node, type_support, topic_name)
5. executor   ←  rclc_executor_init(&executor, &support.context, num_handles, &allocator)
```

Each step depends on what came before it. You cannot initialize publishers before the node, and you cannot initialize the node before support. This is the dependency chain.

---

### Publishers — Declaration, Init, and Use

```cpp
// 1. Declare (static, lives for the entire program)
rcl_publisher_t pub_cmd_vel;

// 2. Initialize once in setup
rclc_publisher_init_default(
    &pub_cmd_vel,
    &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(geometry_msgs, msg, TwistStamped),
    TOPIC_CMD_VEL   // defined in vambrace_config.hpp
);

// 3. Publish every loop
rcl_publish(&pub_cmd_vel, &msg_cmd_vel, nullptr);
```

`ROSIDL_GET_MSG_TYPE_SUPPORT` links the publisher to the correct message type at compile time — this is how micro-ROS knows how to serialize data before sending it over WiFi. For array-type messages like `Float64MultiArray`, the data buffer must be manually pointed to a pre-allocated array — **no dynamic allocation, ever**:

```cpp
double left_arm_buffer[1];
msg_left_arm.data.data     = left_arm_buffer;
msg_left_arm.data.size     = 1;
msg_left_arm.data.capacity = 1;
```

---

### RCCHECK and RCSOFTCHECK — Error Handling Without Exceptions

Since there are no exceptions in C, every micro-ROS function returns an `rcl_ret_t` code. The vambrace uses two macros:

```cpp
#define RCCHECK(fn)     { rcl_ret_t rc = fn; if(rc != RCL_RET_OK){ error_loop(); }}
#define RCSOFTCHECK(fn) { rcl_ret_t rc = fn; if(rc != RCL_RET_OK){ /* silent */ }}
```

| Macro | Used for | On failure |
|---|---|---|
| `RCCHECK` | Critical initialization steps | Enters `error_loop()` — halts execution |
| `RCSOFTCHECK` | Recurring runtime operations (publish, spin) | Silently continues |

Initialization *must* succeed — if the node can't be created, there's nothing useful the vambrace can do. But a missed publish is recoverable; the next loop iteration will try again. This asymmetry is a deliberate embedded systems design choice.

---

### The Loop — Heartbeat of the Vambrace

```cpp
void loop() {
    orion_micro_ros_publish(vambrace_cmds);  // Send all 5 topics
    orion_micro_ros_spin(10);                // Process callbacks (10ms window)
    delay(20);                               // ~33Hz cycle
}
```

`rclc_executor_spin_some()` is non-blocking — it processes whatever callbacks are ready within the given timeout and returns immediately. This is critical on embedded systems where a blocking `spin()` would freeze the program. Right now the executor has zero handles registered (no subscribers yet), but the structure is already in place for when they're added.

---

## 🎯 Challenge Posed

> *"For now, I am receiving fixed information. I hope you change that soon Felipe."* — ORION

For now, only the structures matters as this is the base of the rest of the application. Also, this will allow us to focus on the different elements integration without mixing them.

---

## ⏭️ Next Episode

➡️ [Episode 5: The Joystick](episode-5-the-joystick) — The first real input arrives. The ESP32 reads a joystick, `TeleoperationCmd` gets its first real values, and ORION will move for the first time.

---

<div align="center">

**Characters:** Danna, Felipe, David & ORION | **Date:** 2025-MM-DD

[⬅️ Previous: The Tools](episode-3-the-tools) | [🏠 Home](Home) | [Next ➡️: The Joystick](episode-5-the-joystick)

</div>