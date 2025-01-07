Prerequisites
To run the script, ensure you have:
•	Python 3.6+
•	Required libraries: 
o	numpy
o	argon2-cffi
Install dependencies:
pip install numpy argon2-cffi
Running the Script
1.	Clone the repository:
2.	git clone https://github.com/yourusername/aes-key-generator.git
3.	cd aes-key-generator
4.	Execute the script:
5.	python aes_key_generator.py
6.	Enter a password when prompted. The script will:
o	Derive AES-128 keys from the password.
o	Perform encryption operations on random input states.
o	Output the final encryption state in hexadecimal format.
