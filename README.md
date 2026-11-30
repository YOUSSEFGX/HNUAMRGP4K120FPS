# HNUAMRGP4K120FPS
يا رب الليدر يتظبت

عارف ان الموضوع مش اكتر شيء بروفيشنال في الدنيا بس هنتابع جزء من البروجرس بتاعنا هنا


Generally the interfaces would be the linking point between different parts
When the AI wants to take the robot to room 3 it's not efficent for it to give the whole commands including wheel speed current position accelration and other stuff
Instead it will call something like this {"intent": "go_to", "poi": "room 3"}
so the AI only decides the intent, the general purpos, then the navigation part decideds all other stuff on it's own
Also another benefit is we can order the robot to go to a certaion place manualy throught the app by using the same interface

Any other linking would be the same all in the interfaces directory
the other directories are self explainatory

شيء أخر لكل الاجزاء في نهاية المرحلة دي هنكون محددين الفيتشرز الاساسية و كل واحدة هتتنفذ ازاي بتولز ايه و هكذا

# Part 1 (Navigation & Simulation - HW & SW )
assigned pepole ( ... - Youssef Youniss )

current phase: we need to learn the following stuff and possibly some alternatives to decide what pipelines, workflows, and libraries we would use
 we also need to decide and interface protocol for navigation

OS and middleware :	Ubuntu 24.04 + ROS2 Jazzy (laptop: native Ubuntu or dual boot is best, WSL2 is a fallback)
Simulation	: Gazebo (the version paired with Jazzy, Harmonic) + ros_gz bridge
Visualization :	RViz2, optionally Foxglove
Robot description :	URDF/Xacro
Mapping	 : SLAM Toolbox
Localization : and navigation	Nav2 (AMCL, planners, costmaps, behavior trees)
Motor control :	ros2_control with diff_drive_controller, or a custom node
Safety : twist_mux, nav2_collision_monitor, your own Safety Supervisor node
Debugging :	rosbag2, tf2_tools, ros2 topic/node CLI

عايزكم تاخدو فكرة عامة عن كل تول من دول, يبانو كتير بس مش كلهم تولز و فيهم حاجات متكررة و كده

Required results : having an inital broad plan for how the navigatoin would go
Next phase : Building the robot in a simulation and start working on the actual navigation

# Part 2 (LLM)
assigned people ( ... - Youssef Youniss )

احنا ممكن نعمل حاجتين يا اما نعدل على مودل اوبن سورس جاهز او نعمله و نمرنه من الصفر
التعديل ده هيبقى تغير كافي انه يبقى اسمه المودل بتاعنا بردو و هندربو على حاجات ليها دعوة بالأثار و مال إلى ذلك يعني

شايف ممكن نستعمل بايثون 3.11 او 3.12 يعتبر ثابت و جديد لان بعض الاصدارات الحديثة ملهاش شوية ليبراريز معينة لسه

في شوية حاجات اعتقعد هنحتاجها بس لسه مش متاكد منها اوي عكس حاجات النافجيشن متاكد نوعا ما
محتاجين نبص و نشوف لو محتاجين كل ده فعلا او لا
( ده في حالة اننا هناخد مودل متواجد نعدل عليه، مبفهمش اوي في المودلات و كده فا لو شايفين نبني من الصفر شيء ممكن يبقى تمام )
Language : Python 3.11+
LLM runtime : llama.cpp (more control, supports grammar-constrained output) or Ollama (easier to start)
Models :	Qwen2.5 (1.5B or 3B), Llama 3.2 (1B or 3B), Gemma small variants, in GGUF Q4 quantization
Speech-to-text :	whisper.cpp (tiny/base/small) or Vosk
Text-to-speech :	Piper
Embeddings : A small model such as bge-small or MiniLM, via sentence-transformers or ONNX
Vector store :	ChromaDB or sqlite-vec
API layer :	FastAPI (with streaming)
Validation :	Pydantic for the whitelist and structured outputs
Evaluation :	jiwer (word error rate), your own Q&A test set
Monitoring :	htop, vcgencmd measure_temp


# part 3 (Application & Robot UI)
assigned people ( Youssef Elsayed - Youssef Youniss )

Current phase : deciding on the APIs, DataBase and other stuff
مش محتاجة كلام كتير يعني يوسف السيد هيشيل كل حاجة
HE GOT THIS 

Next phase : Back end And Map systtem
