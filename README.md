# -import time
from gpiozero import PWMOutputDevice, DigitalOutputDevice

# --- LEFT MOTOR SETUP ---
# ENA = Speed Pin, IN1 & IN2 = Direction Pins
ena = PWMOutputDevice(12, active_high=True, initial_value=0, frequency=100)
in1 = DigitalOutputDevice(24)
in2 = DigitalOutputDevice(25)

# --- RIGHT MOTOR SETUP ---
# ENB = Speed Pin, IN3 & IN4 = Direction Pins
enb = PWMOutputDevice(13, active_high=True, initial_value=0, frequency=100)
in3 = DigitalOutputDevice(5)
in4 = DigitalOutputDevice(6)

print("🚀 Starting Motor Test! Make sure the robot is propped up on a box.")
time.sleep(1)

# 1. Set Directions to Forward
in1.on()
in2.off()
in3.on()
in4.off()

# 2. Give them full or half throttle (0.5 = 50% speed)
print("Moving forward...")
ena.value = 0.5
enb.value = 0.5

# 3. Keep running for 3 seconds
time.sleep(3)

# 4. Emergency Stop everything
print("Stopping motors.")
ena.value = 0
enb.value = 0
in1.off()
in2.off()
in3.off()
in4.off()

print("🏁 Test Complete!")
