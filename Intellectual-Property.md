I worked solo on this project and all of this code is my property. 

Here is all of my property for my code.

--Test your pattern recognition and reaction time
--Malcolm Smitherman

library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.std_logic_unsigned.all;


entity ProjectF is
	port(
	clk1    : in std_logic; --Clock for the counter
	x1speed : in std_logic; --Difficulty settings
	x2speed : in std_logic;
	x4speed : in std_logic;
	x16speed: in std_logic;
	stopBut : in std_logic;
	
	LEDR6  : out std_logic; --Led's that will be used to create the game
	LEDR5  : out std_logic;
	LEDR4  : out std_logic;
	LEDR3  : out std_logic;
	LEDR2  : out std_logic;
	LEDR1  : out std_logic;
	LEDR0  : out std_logic;
	LEDG7  : out std_logic;
	LEDG6  : out std_logic;
	LEDG5  : out std_logic;
	LEDG4  : out std_logic;
	LEDG3  : out std_logic;
	LEDG2  : out std_logic;
	LEDG1  : out std_logic;
	LEDG0  : out std_logic
	
	);
	
	end entity ProjectF;
	
architecture Behavioral of ProjectF is

	type state_type is (Lv1_A, Lv1_B, Lv1_C, Lv1_D, Lv1_E, Lv1_F, Lv1_G, Lv1_H, error, Lv2_trans, Lv3_trans,
	  Lv2_A, Lv2_B, Lv2_C, Lv2_D, Lv2_E, Lv2_F, Lv2_G, Lv2_H, Lv2_I, Lv2_J, Lv2_K, Lv2_L,
	  Lv3_A, Lv3_B, Lv3_C, Lv3_D, Lv3_E, Lv3_F, Lv3_G, Lv3_H, Lv3_I, Lv3_J, Lv3_K, Lv3_L, Lv3_M,
	  YOU_WIN1, YOU_WIN2, YOU_WIN3, YOU_WIN4, YOU_WIN5, YOU_WIN6, YOU_WIN7, YOU_WIN8, YOU_WIN9, YOU_WIN10, YOU_WIN11, YOU_WIN12, YOU_WIN13, YOU_WIN14, YOU_WIN15, YOU_WIN16, YOU_WIN17, YOU_WIN18, YOU_WIN19, YOU_WIN20, YOU_WIN21 ); --States that FSM goes through, Lv1-Lv3 & WIN states
	signal state : state_type := Lv1_A;
	
	signal count           : std_logic_vector(32 downto 0); --count for Lv1
	signal count2trans     : std_logic_vector(32 downto 0); --count for Lv2 transiton
	signal count2trans2    : std_logic_vector(32 downto 0); --count for Lv2 transiton
	signal count2          : std_logic_vector(32 downto 0); --count for Lv2
	signal count3trans     : std_logic_vector(32 downto 0); --count for Lv3 transiton
	signal count3trans3    : std_logic_vector(32 downto 0); --count for Lv2 transiton
	signal count3       	  : std_logic_vector(32 downto 0); --count for Lv3
	signal countEr         : std_logic_vector(32 downto 0); --count for Error state
	signal countEr2        : std_logic_vector(32 downto 0); --count for Error state
	signal countWIN1       : std_logic_vector(32 downto 0); --count for Lv3
	signal countWIN2       : std_logic_vector(32 downto 0); --count for Lv3
	signal countWIN3       : std_logic_vector(32 downto 0); --count for Lv3
	signal L6, L5, L4, L3, L2, L1, L0, G7, G6, G5, G4, G3, G2, G1, G0 : std_logic; --Drive Led's
	signal blink : std_logic;
	signal button : std_logic := '0';

	
	
begin
	
	Game: process (clk1)
	
	begin
	
	if rising_edge(clk1) then
	if (button = '1') then
	button <= stopBut;
	end if;
	
	   --111111111111111111111111111111111111111111111111111111111111111111111
	--  LEVEL
	--  LEVEL
	--  LEVEL
	--  LEVEL
	--111111111111111111111111111111111111111111111111111111111111111111111
	
	case state is
	
	--The error state occurs when the player presses stopBut on a non-green LED config
	when error =>
	
	if(countEr < "1110111001101011001010000000") then --250mil
	
	state <= error;
	if countEr2 < "100110001001011010000000" then --50mil
	countEr2 <= countEr2 + 1;
	else
	blink <= not blink;
	countEr2 <= (others => '0');
	end if;
	countEr <= countEr + 1;
	L6 <= blink;
	L5 <= '1';
	L4 <= blink;
	L3 <= '1';
	L2 <= blink;
	L1 <= '1';
	L0 <= blink;
	G7 <= '0';
	
	else
	state <= Lv1_A;
	countEr <= (others => '0');
	end if;
	-------------------------------------------------------------------------------------------------------------------------------------
	  when Lv1_A =>
	  
	if(count < "1011111010111100001000000") then --25 mil scaling by 25 mil each state, this way only one counter variable can be used.
	
	state <= Lv1_A;
	
	L6 <= '1';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '0';
	G5 <= '0';
	G4 <= '0';
	G3 <= '0';
	G2 <= '0';
	G1 <= '0';
	G0 <= '0';
	
	if (x1speed = '1') then --implement difficulty
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv1_B;
	end if;
	
	when Lv1_B =>
	
	if(count < "10111110101111000010000000") then --50mil
	
	state <= Lv1_B;
	
	L6 <= '0';
	L5 <= '1';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv1_C;
	end if;
	
	when Lv1_C =>
	
	if(count < "100011110000110100011000000") then --75mil
	
	state <= Lv1_C;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '1';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv1_D;
	end if;
	
	when Lv1_D =>
	
	if(count < "101111101011110000100000000") then --100mil
	
	state <= Lv1_D;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '1';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv1_E;
	end if;
	
	when Lv1_E =>
	
	if(count < "111011100110101100101000000") then --125mil
	
	state <= Lv1_E;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	else
	state <= Lv1_F;
	end if;
	
	when Lv1_F =>
	
	if(count < "1000111100001101000110000000") then --150mil
	
	state <= Lv1_F;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv1_G;
	end if;
	
	when Lv1_G =>
	
	if(count < "1010011011100100100111000000") then --175mil
	
	state <= Lv1_G;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv1_H;
	end if;
	
	when Lv1_H =>
	
	if(count < "1101011010010011101001000000") then --225mil
	
	state <= Lv1_H;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	
	if (x1speed = '1') then
	count <= count + 1;
	elsif (x2speed = '1') then
	count <= count + 2;
	elsif (x4speed = '1') then
	count <= count + 4;
	elsif (x16speed = '1') then
	count <= count + 16;
	end if;
	
	if (stopBut = '0') then
	state <= Lv2_trans;
	end if;
	
	else
	count <= (others => '0');
	state <= Lv1_A;
	end if;
	
	--22222222222222222222222222222222222222222222222222222222222222222222222
	--  LEVEL
	--  LEVEL
	--  LEVEL
	--  LEVEL
	--22222222222222222222222222222222222222222222222222222222222222222222222
	
	when Lv2_trans =>
	
	if(count2trans < "1110111001101011001010000000") then --250 mil---------------------------------------------------------------------
	
	state <= Lv2_trans;
	if count2trans2 < "100110001001011010000000" then
	count2trans2 <= count2trans2 + 1;
	else
	blink <= not blink;
	count2trans2 <= (others => '0');
	end if;
	count2trans <= count2trans + 1;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= blink;
	
	if (x1speed = '1') then
	count2trans <= count2trans + 1;
	elsif (x2speed = '1') then
	count2trans <= count2trans + 1;
	elsif (x4speed = '1') then
	count2trans <= count2trans + 1;
	elsif (x16speed = '1') then
	count2trans <= count2trans + 1;
	end if;
	
	else
	state <= Lv2_A;
	count2trans <= (others => '0');
	end if;
	
	when Lv2_A =>
	  
	if(count2 < "1011111010111100001000000") then --25 mil 
	
	state <= Lv2_A;
	
	L6 <= '1';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv2_B;
	end if;
	
	when Lv2_B =>
	  
	if(count2 < "10111110101111000010000000") then --50 mil 
	
	state <= Lv2_B;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '1';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv2_C;
	end if;
	
	when Lv2_C =>
	  
	if(count2 < "100011110000110100011000000") then --75 mil 
	
	state <= Lv2_C;
	
	L6 <= '0';
	L5 <= '1';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_D;
	end if;
	
	when Lv2_D =>
	  
	if(count2 < "101111101011110000100000000") then --100 mil 
	
	state <= Lv2_D;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '1';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_E;
	end if;
	
	when Lv2_E =>
	  
	if(count2 < "111011100110101100101000000") then --125 mil 
	
	state <= Lv2_E;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '1';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_F;
	end if;
	
	when Lv2_F =>
	  
	if(count2 < "1000111100001101000110000000") then --150 mil 
	
	state <= Lv2_F;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_G;
	end if;
	
	when Lv2_G =>
	  
	if(count2 < "1010011011100100100111000000") then --175 mil 
	
	state <= Lv2_G;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '1';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_H;
	end if;
	
	when Lv2_H =>
	  
	if(count2 < "1011111010111100001000000000") then --200 mil 
	
	state <= Lv2_H;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv2_I;
	end if;
	
	when Lv2_I => 
	
	if(count2 < "1101011010010011101001000000") then --225 mil 
	
	state <= Lv2_I;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_J;
	end if;
	
	when Lv2_J =>
	
	if(count2 < "1110111001101011001010000000") then --250 mil 
	
	state <= Lv2_J;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv2_K;
	end if;
	
	when Lv2_K =>
	
	if(count2 < "10000011001000010101011000000") then --275 mil 
	
	state <= Lv2_K;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv2_L;
	end if;
	
	when Lv2_L =>
	
	if(count2 < "10011010111110001101101000000") then --325 mil 
	
	state <= Lv2_L;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	
	if (x1speed = '1') then 
	count2 <= count2 + 1;
	elsif (x2speed = '1') then
	count2 <= count2 + 2;
	elsif (x4speed = '1') then
	count2 <= count2 + 4;
	elsif (x16speed = '1') then
	count2 <= count2 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= Lv3_trans;
	end if;
	
	else
	count2 <= (others => '0');
	state <= Lv2_A;
	end if;
	
	when Lv3_trans =>
	
	if(count3trans < "1110111001101011001010000000") then --250 mil-----------------------------------------------------------------------------
	
	state <= Lv3_trans;
	if count3trans3 < "100110001001011010000000" then
	count3trans3 <= count3trans3 + 1;
	else
	blink <= not blink;
	count3trans3 <= (others => '0');
	end if;
	count3trans <= count3trans + 1;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= blink;
	
	if (x1speed = '1') then
	count3trans <= count3trans + 1;
	elsif (x2speed = '1') then
	count3trans <= count3trans + 1;
	elsif (x4speed = '1') then
	count3trans <= count3trans + 1;
	elsif (x16speed = '1') then
	count3trans <= count3trans + 1;
	end if;
	
	else
	state <= Lv3_A;
	count3trans <= (others => '0');
	end if; -----------------------------------------------------------------------------------------------------------------------------
	
	--33333333333333333333333333333333333333333333333333333333333333333333333
	--  LEVEL
	--  LEVEL
	--  LEVEL
	--  LEVEL
	--33333333333333333333333333333333333333333333333333333333333333333333333
	
	when Lv3_A =>
	
	if(count3 < "10111110101111000010000000") then --50 mil 
	
	state <= Lv3_A;
	
	L6 <= '1';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	
	else
	state <= Lv3_B;
	end if;
	
	when Lv3_B =>
	
	if(count3 < "100011110000110100011000000") then --75 mil 
	
	state <= Lv3_B;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv3_C;
	end if;
	
	when Lv3_C =>
	
	if(count3 < "101111101011110000100000000") then --100 mil 
	
	state <= Lv3_C;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '1';
	L3 <= '0';
	L2 <= '1';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	
	else
	state <= Lv3_D;
	end if;
	
	when Lv3_D =>
	
	if(count3 < "111011100110101100101000000") then --125 mil 
	
	state <= Lv3_D;
	
	L6 <= '0';
	L5 <= '1';
	L4 <= '1';
	L3 <= '1';
	L2 <= '1';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv3_E;
	end if;
	
	when Lv3_E =>
	
	if(count3 < "1000111100001101000110000000") then --150 mil 
	
	state <= Lv3_E;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '1';
	L3 <= '1';
	L2 <= '1';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	
	else
	state <= Lv3_F;
	end if;
	
	when Lv3_F =>
	
	if(count3 < "1010011011100100100111000000") then --175 mil 
	
	state <= Lv3_F;
	
	L6 <= '0';
	L5 <= '1';
	L4 <= '1';
	L3 <= '0';
	L2 <= '1';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv3_G;
	end if;
	
	when Lv3_G =>
	
	if(count3 < "1011111010111100001000000000") then --200 mil 
	
	state <= Lv3_G;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv3_H;
	end if;
	
	when Lv3_H =>
	
	if(count3 < "1101011010010011101001000000") then --225 mil 
	
	state <= Lv3_H;
	
	L6 <= '1';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv3_I;
	end if;
	
	when Lv3_I =>
	
	if(count3 < "1110111001101011001010000000") then --250 mil 
	
	state <= Lv3_I;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv3_J;
	end if;
	
	when Lv3_J =>
	
	if(count3 < "10000011001000010101011000000") then --275 mil 
	
	state <= Lv3_J;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv3_K;
	end if;
	
	when Lv3_K =>
	
	if(count3 < "10001111000011010001100000000") then --300 mil 
	
	state <= Lv3_K;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '1';
	L2 <= '1';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	else
	state <= Lv3_L;
	end if;
	
	when Lv3_L =>
	
	if(count3 < "10011010111110001101101000000") then --325 mil 
	
	state <= Lv3_L;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= error;
	end if;
	
	
	else
	state <= Lv3_M;
	end if;
	
	when Lv3_M =>
	
	if(count3 < "10110010110100000101111000000") then --375 mil 
	
	state <= Lv3_M;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '1';
	G7 <= '1';
	
	if (x1speed = '1') then 
	count3 <= count3 + 1;
	elsif (x2speed = '1') then
	count3 <= count3 + 2;
	elsif (x4speed = '1') then
	count3 <= count3 + 4;
	elsif (x16speed = '1') then
	count3 <= count3 + 16;
	end if;
	
	if (stopBut = '0') then
	state <= YOU_WIN1;
	end if;
	
	else
	count3 <= (others => '0');
	state <= Lv3_A;
	end if;
	
	-------------------------------------------------------------------------------------------------------------------------------------------------------------
	-------------------------------------------------------------------------------------------------------------------------------------------------------------
	
	when YOU_WIN1 =>
	
	if(countWIN1 < "1110111001101011001010000000") then --250 mil
	
	state <= YOU_WIN1;
	if countWIN2 < "100110001001011010000000" then
	countWIN2 <= countWIN2 + 1;
	else
	blink <= not blink;
	countWIN2 <= (others => '0');
	end if;
	countWIN1 <= countWIN1 + 1;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= blink;
	G6 <= blink;
	G5 <= blink;
	G4 <= blink;
	G3 <= blink;
	G2 <= blink;
	G1 <= blink;
	G0 <= blink;
	
	if (x1speed = '1') then
	countWIN1 <= countWIN1 + 1;
	elsif (x2speed = '1') then
	countWIN1 <= countWIN1 + 1;
	elsif (x4speed = '1') then
	countWIN1 <= countWIN1 + 1;
	elsif (x16speed = '1') then
	countWIN1 <= countWIN1 + 1;
	end if;
	
	else
	state <= YOU_WIN2;
	
	end if; 
	
	when YOU_WIN2 =>
	  
	if(countWIN3 < "1011111010111100001000000") then --25 mil 
	
	state <= YOU_WIN2;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN3;
	
	
	end if;
	
	when YOU_WIN3 =>
	  
	if(countWIN3 < "1011111010111100001000000") then --50 mil 
	
	state <= YOU_WIN3;
	
	L6 <= '1';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN4;
	
	
	end if;
	
	when YOU_WIN4 =>
	  
	if(countWIN3 < "100011110000110100011000000") then --50 mil 
	
	state <= YOU_WIN4;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN5;
	
	
	end if;
	
	when YOU_WIN5 =>
	  
	if(countWIN3 < "101111101011110000100000000") then --50 mil 
	
	state <= YOU_WIN5;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '1';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN6;
	
	end if;
	
	when YOU_WIN6 =>
	  
	if(countWIN3 < "111011100110101100101000000") then --50 mil 
	
	state <= YOU_WIN6;
	
	L6 <= '0';
	L5 <= '1';
	L4 <= '1';
	L3 <= '1';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN7;
	
	
	end if;
	
	when YOU_WIN7 =>
	  
	if(countWIN3 < "1000111100001101000110000000") then --50 mil 
	
	state <= YOU_WIN7;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '1';
	L3 <= '1';
	L2 <= '1';
	L1 <= '0';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN8;

	
	end if;
	
	when YOU_WIN8 =>
	  
	if(countWIN3 < "1010011011100100100111000000") then --50 mil 
	
	state <= YOU_WIN8;

	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '1';
	L2 <= '1';
	L1 <= '1';
	L0 <= '0';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN9;
	
	
	end if;
	
	when YOU_WIN9 =>
	  
	if(countWIN3 < "1011111010111100001000000000") then --50 mil 
	
	state <= YOU_WIN9;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '1';
	L0 <= '1';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN10;
	
	
	end if;
	
	when YOU_WIN10 =>
	  
	if(countWIN3 < "1101011010010011101001000000") then --50 mil 
	
	state <= YOU_WIN10;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '1';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN11;
	
	
	end if;
	
	when YOU_WIN11 =>
	  
	if(countWIN3 < "1110111001101011001010000000") then --50 mil 
	
	state <= YOU_WIN11;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '1';
	G7 <= '1';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN12;
	
	
	end if;
	
	when YOU_WIN12 =>
	  
	if(countWIN3 < "10000011001000010101011000000") then --50 mil 
	
	state <= YOU_WIN12;
	
	L6 <= '1';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '0';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN13;
	
	
	end if;
	
	when YOU_WIN13 =>
	  
	if(countWIN3 < "10001111000011010001100000000") then --50 mil 
	
	state <= YOU_WIN13;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '0';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN14;
	
	
	end if;
	
	when YOU_WIN14 =>
	  
	if(countWIN3 < "10011010111110001101101000000") then --50 mil 
	
	state <= YOU_WIN14;
	
	L6 <= '1';
	L5 <= '1';
	L4 <= '1';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '0';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN15;
	
	
	end if;
	
	when YOU_WIN15 =>
	  
	if(countWIN3 < "10100110111001001001110000000") then --50 mil 
	
	state <= YOU_WIN15;
	
	L6 <= '0';
	L5 <= '1';
	L4 <= '1';
	L3 <= '1';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '0';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN16;
	
	
	end if;
	
	when YOU_WIN16 =>
	  
	if(countWIN3 < "10110010110100000101111000000") then --50 mil 
	
	state <= YOU_WIN16;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '1';
	L3 <= '1';
	L2 <= '1';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN17;
	
	
	end if;
	
	when YOU_WIN17 =>
	  
	if(countWIN3 < "10111110101111000010000000000") then --50 mil 
	
	state <= YOU_WIN17;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '1';
	L2 <= '1';
	L1 <= '1';
	L0 <= '0';
	G7 <= '0';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN18;
	
	
	end if;
	
	when YOU_WIN18 =>
	  
	if(countWIN3 < "11001010101001111110001000000") then --50 mil 
	
	state <= YOU_WIN18;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '1';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '1';
	G0 <= '1';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN19;
	
	
	end if;
	
	when YOU_WIN19 =>
	  
	if(countWIN3 < "11100010011111110110011000000") then --50 mil 
	
	state <= YOU_WIN19;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '1';
	L0 <= '1';
	G7 <= '0';
	G6 <= '1';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN20;
	
	
	end if;
	
	when YOU_WIN20 =>
	  
	if(countWIN3 < "11101110011010110010100000000") then --50 mil 
	
	state <= YOU_WIN20;
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '1';
	G7 <= '0';
	G6 <= '0';
	G5 <= '1';
	G4 <= '1';
	G3 <= '1';
	G2 <= '1';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= YOU_WIN21;
	
	
	end if;
	
	when YOU_WIN21 =>
	  
	if(countWIN3 < "11111010010101101110101000000") then --50 mil 
	
	state <= YOU_WIN21;
	
	L6 <= '0';
	L5 <= '0';
	L4 <= '0';
	L3 <= '0';
	L2 <= '0';
	L1 <= '0';
	L0 <= '0';
	G7 <= '0';
	G6 <= '0';
	G5 <= '0';
	G4 <= '0';
	G3 <= '0';
	G2 <= '0';
	G1 <= '0';
	G0 <= '0';
	
	
	
	if (x1speed = '1') then 
	countWIN3 <= countWIN3 + 2;
	elsif (x2speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x4speed = '1') then
	countWIN3 <= countWIN3 + 2;
	elsif (x16speed = '1') then
	countWIN3 <= countWIN3 + 2;
	end if;
	
	else
	state <= Lv1_A;
	countWIN3 <= (others => '0');
	
	end if;
	
	--when others => Lv1_A;
	
	end case;
	end if;
	

	end process;

	LEDR6 <= L6;
	LEDR5 <= L5;
	LEDR4 <= L4;
	LEDR3 <= L3;
	LEDR2 <= L2;
	LEDR1 <= L1;
	LEDR0 <= L0;
	LEDG7 <= G7;
	LEDG6 <= G6;
	LEDG5 <= G5;
	LEDG4 <= G4;
	LEDG3 <= G3;
	LEDG2 <= G2;
	LEDG1 <= G1;
	LEDG0 <= G0;
	
	
end architecture;