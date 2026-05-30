# Gazebo
Gazebo is the simulation environment we use to test the drone's behavior in real time. Due to the difficulty in portability, as of now we can only run gazebo on the jetson itself (or on a Linux computer). The jetson also has QgroundControl installed. To run tests on the sim, the following setup workflow is required (needs 2 terminals):
### 1
go into the PX4 autopilot directory. The binaries to run a drone in an environment are located here.
````
cd PX4-Autopilot
````
Within this directory, we will run a make of a specific drone model, in a specific premade gazebo world.
````
PX4_GZ_WORLD=lawn PX4_HOME_LAT=45.5065396 PX4_HOME_LON=-73.5802817 PX4_HOME_ALT=15 PX4_GZ_MODEL=gz_x500 make px4_sitl gz_x500
````
The PX4_GZ_WORLD environment variable can be changed to another premade gazebo world. You can choose which world to load the drone in from `/usr/share/gz/gz-sim*/worlds` or `~/PX4-Autopilot/Tools/simulation/gz/worlds/` (within these directories). just write the name of the world without the .sdf extension. PX4_GZ_MODEL indicates the type of drone we want to load in the environment. The simple quadrotor is labelled gz_x500, so generally this does not need to be modified. 

Once this is done, the next step would be to execute QGroundControl (no particular order, you can start QGC first or PX4 gazebo first). In *another terminal*, you can run:
````
flatpak run org.mavlink.qgroundcontrol
````
This will launch QGroundControl. it should automatically connect to the drone in the sim. if the top left shows NOT READY and is red, then it means the px4 instance lsot connection with QGC. rerun the PX4 line and it should turn green.Now all that is left is to run the script in sitl mode.

The test files in the repo all should have a "--sitl" argument. This allows the tests to be run within a gazebo environment, all while keeping the integrity of the hardware tests. For example:
````
python3 test_hover.py --sitl
````
## Editing Steps to Create a Simulation of a Drone In Webots with a Lidar

1. Open a sample world with (robots->dji->mavic->mavic_2_pro.wbt)
2. Implement the front camera with : Overlays (top bar) -> MAVIC 2 PRO OVERLAYS -> CAMERA DEVICE -> SHOW
3. In the tree, MAVIC2PRO "MAVIC 2 PRO" - "Go in bodySlot" - Right click for add new - search for Lidar and add it
4. In the tree, go in controller(just click to edit it) "mavic2pro"

Copy this code:

```c
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <direct.h>

#include <webots/robot.h>
#include <webots/camera.h>
#include <webots/compass.h>
#include <webots/gps.h>
#include <webots/gyro.h>
#include <webots/inertial_unit.h>
#include <webots/keyboard.h>
#include <webots/led.h>
#include <webots/motor.h>
#include <webots/lidar.h>

#define SIGN(x) ((x) > 0) - ((x) < 0)
#define CLAMP(value, low, high) ((value) < (low) ? (low) : ((value) > (high) ? (high) : (value)))

int main(int argc, char **argv) {
  wb_robot_init();
  int timestep = (int)wb_robot_get_basic_time_step();

  // Get and enable devices
  WbDeviceTag imu = wb_robot_get_device("inertial unit");
  wb_inertial_unit_enable(imu, timestep);
  WbDeviceTag gps = wb_robot_get_device("gps");
  wb_gps_enable(gps, timestep);
  WbDeviceTag gyro = wb_robot_get_device("gyro");
  wb_gyro_enable(gyro, timestep);
  wb_keyboard_enable(timestep);
  
  // Lidar Initialization
  WbDeviceTag lidar = wb_robot_get_device("lidar");
  wb_lidar_enable(lidar, timestep);
  wb_lidar_enable_point_cloud(lidar);
  
  // Camera & LEDs
  WbDeviceTag camera = wb_robot_get_device("camera");
  wb_camera_enable(camera, timestep);
  WbDeviceTag front_left_led = wb_robot_get_device("front left led");
  WbDeviceTag front_right_led = wb_robot_get_device("front right led");
  WbDeviceTag camera_roll_motor = wb_robot_get_device("camera roll");
  WbDeviceTag camera_pitch_motor = wb_robot_get_device("camera pitch");

  // Propeller Motors
  WbDeviceTag motors[4];
  motors[0] = wb_robot_get_device("front left propeller");
  motors[1] = wb_robot_get_device("front right propeller");
  motors[2] = wb_robot_get_device("rear left propeller");
  motors[3] = wb_robot_get_device("rear right propeller");
  for (int m = 0; m < 4; ++m) {
    wb_motor_set_position(motors[m], INFINITY);
    wb_motor_set_velocity(motors[m], 1.0);
  }

  printf("Mavic 2 Pro: Obstacle Avoidance System Active.\n");

  // Wait for sensors to stabilize
  // Timestep is the time between getting a point and another point
  while (wb_robot_step(timestep) != -1) {
    if (wb_robot_get_time() > 1.0) break;
  }

  const double k_vertical_thrust = 68.5;
  const double k_vertical_offset = 0.6;
  const double k_vertical_p = 3.0;
  const double k_roll_p = 50.0;
  const double k_pitch_p = 30.0;
  double target_altitude = 1.0;
  
  //S.S. open the file
  FILE *f = fopen("pointcloud.csv", "w");
  if (f != NULL) {
    // 2. Add a header line so Excel/Python knows which column is which
    fprintf(f, "X,Y,Z\n"); 
  }
  
  //S.S.
  int step_counter = 0;
  
  while (wb_robot_step(timestep) != -1) {
    const double time = wb_robot_get_time();

    // 1. Retrieve Sensors
    const double roll = wb_inertial_unit_get_roll_pitch_yaw(imu)[0];
    const double pitch = wb_inertial_unit_get_roll_pitch_yaw(imu)[1];
    const double altitude = wb_gps_get_values(gps)[2];
    const double roll_velocity = wb_gyro_get_values(gyro)[0];
    const double pitch_velocity = wb_gyro_get_values(gyro)[1];

    // 2. Lidar Logic for Obstacle Avoidance
    const WbLidarPoint *point_cloud = wb_lidar_get_point_cloud(lidar);
    int width = wb_lidar_get_horizontal_resolution(lidar);
    int height = wb_lidar_get_number_of_layers(lidar);
    int total_points = width * height;
    
    //S.S. Write points in the file
    step_counter++;
    if (step_counter % 20 == 0) {
    printf("Recording step: %d | Points detected: %d\n", step_counter, total_points);
    }

    if (step_counter % 20 == 0 && point_cloud) {
        // 1. Get current drone state for this specific frame
        const double *rpy = wb_inertial_unit_get_roll_pitch_yaw(imu); // [roll, pitch, yaw]
        const double *gps_pos = wb_gps_get_values(gps);               // [x, y, z]
        
        double roll  = rpy[0];
        double pitch = rpy[1];
        double yaw   = rpy[2];
        
        for (int i = 0; i < total_points; i++) {
          if (point_cloud[i].x != INFINITY) {
              // Current local point from Lidar
              double lx = point_cloud[i].x;
              double ly = point_cloud[i].y;
              double lz = point_cloud[i].z;
          
              // 2. Simplified Rotation (Simplified for readability, usually a 3x3 matrix)
              // This rotates the point based on the drone's current orientation
              double x_rot = lx * cos(yaw) * cos(pitch) + ly * (cos(yaw) * sin(pitch) * sin(roll) - sin(yaw) * cos(roll)) + lz * (cos(yaw) * sin(pitch) * cos(roll) + sin(yaw) * sin(roll));
              double y_rot = lx * sin(yaw) * cos(pitch) + ly * (sin(yaw) * sin(pitch) * sin(roll) + cos(yaw) * cos(roll)) + lz * (sin(yaw) * sin(pitch) * cos(roll) - cos(yaw) * sin(roll));
              double z_rot = lx * (-sin(pitch)) + ly * cos(pitch) * sin(roll) + lz * cos(pitch) * cos(roll);
          
              // 3. Global Translation (Add GPS position)
              double global_x = x_rot + gps_pos[0];
              double global_y = y_rot + gps_pos[1];
              double global_z = z_rot + gps_pos[2];
          
              // 4. Save the GLqqQQQQQQQQQQOBAL point
              fprintf(f, "%f,%f,%f\n", global_x, global_y, global_z);
          }//closes the if statement
        }//for stat
        fflush(f); // Force write to disk so you can see it while running
    }//if
          
    // 3. Keyboard Input (Manual override)
    double roll_disturbance = 0.0;
    double pitch_disturbance = 0.0;
    double yaw_disturbance = 0.0;
    int key = wb_keyboard_get_key();
    while (key > 0) {
      switch (key) {
      //S.S. Case Q
        case 'Q':printf("123");wb_robot_cleanup();fclose(f);printf("File saved. Exiting...\n");exit(0);break;
        case WB_KEYBOARD_UP:    pitch_disturbance = -2.0; break;
        case WB_KEYBOARD_DOWN:  pitch_disturbance = 2.0;  break;
        case WB_KEYBOARD_RIGHT: yaw_disturbance = -1.3;   break;
        case WB_KEYBOARD_LEFT:  yaw_disturbance = 1.3;    break;
        case (WB_KEYBOARD_SHIFT + WB_KEYBOARD_UP):   target_altitude += 0.05; break;
        case (WB_KEYBOARD_SHIFT + WB_KEYBOARD_DOWN): target_altitude -= 0.05; break;
      }
      key = wb_keyboard_get_key();
    }

    // 4. Stabilization & Actuation
    const double roll_input = k_roll_p * CLAMP(roll, -1.0, 1.0) + roll_velocity + roll_disturbance;
    const double pitch_input = k_pitch_p * CLAMP(pitch, -1.0, 1.0) + pitch_velocity + pitch_disturbance;
    const double yaw_input = yaw_disturbance;
    const double clamped_diff_alt = CLAMP(target_altitude - altitude + k_vertical_offset, -1.0, 1.0);
    const double vertical_input = k_vertical_p * pow(clamped_diff_alt, 3.0);

    const double m_inputs[4] = {
      k_vertical_thrust + vertical_input - roll_input + pitch_input - yaw_input,
      -(k_vertical_thrust + vertical_input + roll_input + pitch_input + yaw_input),
      -(k_vertical_thrust + vertical_input - roll_input - pitch_input + yaw_input),
      k_vertical_thrust + vertical_input + roll_input - pitch_input - yaw_input
    };
    
    for (int i=0; i<4; i++) wb_motor_set_velocity(motors[i], m_inputs[i]);

    // Camera stabilization
    wb_motor_set_position(camera_roll_motor, -0.115 * roll_velocity);
    wb_motor_set_position(camera_pitch_motor, -0.1 * pitch_velocity);
  }
  //S.S.closing
  fclose(f);
  
  wb_robot_cleanup();
  return EXIT_SUCCESS;
}
```

It will create a CSV file and it will create a point in each 20 sec (it can be adapted).
Save it, click the setting button and reload the world.
Open an existing file in the small tool bar (right top).
You will find a file "pointcloud.csv". Comments with S.S. just mean that we added this code afterwards. 
