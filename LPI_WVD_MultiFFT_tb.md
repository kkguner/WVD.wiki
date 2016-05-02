library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;
use ieee.math_real.all;

library work;
use work.LPI_Global_Variables_pkg.all;

entity LPI_WVD_MultiFFT_tb is
end LPI_WVD_MultiFFT_tb;

architecture sim of LPI_WVD_MultiFFT_tb is
	
	signal clk_ext: std_logic:='0';
	signal clk_ext_slow: std_logic:='0';
	signal rst_ext: std_logic:='1';
	
	signal vin1p, vin2p: real:=0.0;
	signal t: real := 0.0;
	constant t_wave_calc_r: real:= 8.0e-9;	-- Bu ikisi
	constant t_wave_calc_t: time:= 8 ns;	-- aynı olacak.
 	constant fif: real:=30.0e6;--12.5e6;--40.0e+6;--12.5e+6;	--IF frequency = 10 MHz (10 MHz 9.375 MHz'e daha yakın oldugundan 6. bin de sonuc max oluyor)
 	
 	-- Signals for FMCW
	--constant tb: real:=clk_sampling_period;	--Sampling period = 1/fs
	constant DeltaF: real:=2.0*10.8e+6;	--Modulation Bandwith = 1 MHz. Yani frekans 7 MHZ ile 13 MHz arasında olacak. (fif-DeltaF/2 den fif+DeltaF/2 ye kadar)
--	constant tm: real:=real((fft_size_N/2)/2) * real((fft_size_N/2)/NumberOfFFTCores) * t_wave_calc_r;-- 16.384e-6;	--Modulation Time (us): 1024 blokta tek ramp icin 525us, cift ramp icin 263us. 256 blokta tek ramp icin 33us, cift ramp icin 17us.
	constant tm: real:=20.0e-6;
	signal fmp: real := 0.0;--Modulation frequency for positive slope
	signal phi_t: real := 0.0;--Phase of the signal
	constant Amp_signal: real:=1.25;
	
--	-- Signals for Polyphase Codes
--	signal I_signal, Q_signal: real:=0.0;
--	--constant t_sample: time := 20 ns;
--	--constant t_clk: time := 10 ns;
--	constant	M_noofphases			: integer:=12;--16;--8 idi
--	--signal time_for_cpp: real:=0.0;
--	constant cpp: integer:=5;--2;--4 idi
--	constant time_for_cpp_max: real:=real(cpp)/fif;
--	signal phi_ij: real:=0.0;
--	signal cos_angle: real:=0.0;
--	constant Amp_signal: real:=1.25;
	

	signal FMC150_conv								: std_logic;
	signal FMC150_dv									: std_logic;
	signal FMC150_result1							: signed(FMC150_bit_resolution-1 downto 0);
	signal FMC150_result2							: signed(FMC150_bit_resolution-1 downto 0);
 	signal signal_found_all								: std_logic_vector(6 downto 0);	
-- 	signal rst_to_tb									: std_logic;

 	--adc_sample_cnt_max_for_nextFFT_SRload_vio : in unsigned(fft_log2N_bitwidth-1 downto 0):=to_unsigned(adc_sample_cnt_max_for_nextFFT_SRload_min,fft_log2N_bitwidth);--natural range 0 to fft_size_N-1;
	signal adc_sample_cnt_max_for_nextFFT_SRload_vio : unsigned(fft_log2N_bitwidth-2 downto 0):=to_unsigned(40,fft_log2N_bitwidth-1);--natural range 0 to fft_size_N-1;
	signal detection_threshold_after_HT_vio : unsigned(fft_log2N_bitwidth-2 downto 0):=to_unsigned(14,7);
	
	signal HM_MaxMax_theta_top					: integer range SCFHT_theta_begin to SCFHT_theta_end;
	signal Fc_center_freq_kHz_top				: signed(fft_log2N_bitwidth-1+log2_NumberOfFFTBlocks+20-1 downto log2_NumberOfFFTBlocks+log2_NumberOfFFTBlocks+1);
	signal BW_BandWidth_kHz_top				: signed(31 downto fft_log2N_bitwidth);
	signal Tm_Modulation_Time_pSec_top		: signed(31 downto 0);

	signal HM_MaxMax_theta_top_latched					: integer range SCFHT_theta_begin to SCFHT_theta_end:=SCFHT_theta_begin;
	signal Fc_center_freq_kHz_top_latched				: signed(fft_log2N_bitwidth-1+log2_NumberOfFFTBlocks+20-1 downto log2_NumberOfFFTBlocks+log2_NumberOfFFTBlocks+1):=(others => '0');
	signal BW_BandWidth_kHz_top_latched					: signed(31 downto fft_log2N_bitwidth):=(others => '0');
	signal Tm_Modulation_Time_pSec_top_latched		: signed(31 downto 0):=(others => '0');
	
	signal Adding_NewParams_done					: std_logic:='0';
	signal HM_MaxMax_theta_top_Sum 				: signed(7+4 downto 0):=(others => '0');
	signal Fc_center_freq_kHz_top_Sum			: signed(Fc_center_freq_kHz_top'length-1+4 downto 0):=(others => '0');
	signal BW_BandWidth_kHz_top_Sum				: signed(BW_BandWidth_kHz_top'length-1+4 downto 0):=(others => '0');
	signal Tm_Modulation_Time_pSec_top_Sum		: signed(Tm_Modulation_Time_pSec_top'length-1+4 downto 0):=(others => '0');

	signal LPI_Parameters_ready_top			: std_logic;
	signal Add_NewParams							: std_logic:='0';

	-- synthesis translate_off
	file xn_re_regarray_latched_file : text;
	shared variable xn_re_regarray_latched_line: line;
	file xn_re_file : text;
	shared variable xn_re_line: line;
	signal xn_equal_0_var		: natural range 0 to 16:= 0;
	file xk_re_regarray_file : text;
	shared variable xk_re_regarray_line: line;
	-- synthesis translate_on
	
begin

	clk_ext <= not clk_ext after clk_ext_halfperiod;
	clk_ext_slow <= not clk_ext_slow after 2500 ps;--clk_ext_period; 2500ps olursa clk_ext_slow=200 MHz olur
	rst_ext <= '0' after 3*clk_ext_period;
	
-- -- synthesis translate_off
-- 	process
-- 	begin
-- 		if (start_FFTCores(0)/='1') then
-- 			wait until start_FFTCores(0) = '1';
-- 			file_open(xn_re_file,"xn_re_file.txt", WRITE_MODE);
-- 			xn_equal_0_var<=0;
-- 		end if;
-- 		if xn_index(0) = std_logic_vector(to_unsigned((2),fft_log2N_bitwidth)) then
-- 			xn_equal_0_var<=xn_equal_0_var+1;
-- 		end if;
-- 		if xn_equal_0_var=1 or ( xn_equal_0_var=2  and  xn_index(0) <= std_logic_vector(to_unsigned((2),fft_log2N_bitwidth)) ) then
-- 			write(xn_re_line, to_integer(signed(xn_re(0))), right, 14);
-- 			writeline(xn_re_file, xn_re_line);
-- 		elsif xn_equal_0_var=2 then
-- 			file_close(xn_re_file);
-- 			wait;
-- 		end if;
-- 		wait for clk_ext_period;
-- 	end process;
-- 	
-- 	process
-- 	begin
-- 		if (rfd(0)/='1') then
-- 			wait until rfd(0) = '1';
-- 		end if;
-- 		file_open(xn_re_regarray_latched_file,"xn_re_regarray_latched.txt", WRITE_MODE);
-- 		
-- 		for indexn in 0 to (fft_size_N/2-1) loop
-- 			--for time_index in 0 to (stft_image_timewidth-1) loop
-- 				write(xn_re_regarray_latched_line, to_integer(signed(xn_re_regarray_latched(0)(indexn))), right, 14);
-- 				--write(stft_re_vectors_line, character'val(9));-- Tab character
-- 			--end loop;
-- 			writeline(xn_re_regarray_latched_file, xn_re_regarray_latched_line);
-- 		end loop;
-- 		file_close(xn_re_regarray_latched_file);
-- 		wait;
-- 	end process;
-- 	
-- 	process
-- 	begin
-- 		if (edone(0)/='1') then
-- 			wait until edone(0) = '1';
-- 		end if;
-- 		if (to_integer(unsigned(xk_index(0))) /= 1024) then
-- 			wait until (to_integer(unsigned(xk_index(0))) = 1024);
-- 		end if;
-- 		file_open(xk_re_regarray_file,"xk_re_regarray.txt", WRITE_MODE);
-- 		--xk_re_regarray(to_integer(unsigned(xk_index)))<=signed(xk_re);
-- 		for indexk in 0 to (fft_size_N/2-1) loop
-- 			write(xk_re_regarray_line, to_integer(signed(xk_re_regarray(indexk))), right, 14);
-- 			writeline(xk_re_regarray_file, xk_re_regarray_line);
-- 		end loop;
-- 		file_close(xk_re_regarray_file);
-- 		wait;
-- 	end process;
-- 	
-- -- synthesis translate_on
	
	-- FMCW yukari rampali
	FMCW: process
		variable rand_real: real := 0.0;
		variable noise_real: real := 0.0;
	-- 	variable noise_integer : integer := 0;
	 	variable seed1:integer:=844396720;  -- uniform procedure seed1
	 	variable seed2:integer:=821616997;  -- uniform procedure seed2
	 	variable ramp_no:natural:=1;
		variable NoiseState:natural:=0;
	begin
-- 		if rst_ext = '1' then
-- 			wait until rst_ext='0';
-- 		end if;
	 	uniform(seed1, seed2, rand_real);
		--Noise genligi sinus genligine esit olunca matlab'taki WGN ile aynı PSD olusuyor. Ancak burada Normal(Gaussian) degil Uniform var.
	 	noise_real:=Amp_signal*rand_real;--0.0;--Amp_signal*rand_real;-- 0 dB icin sinyal genligi ile aynı yapilir, -3 dB icin 2 katı. -3 dB kotu cikti, 0 dB icin yeterli sonuc var.
-- 		noise_integer <= integer(rand*Amp_signal);  -- 0 dB icin sinyal genligi ile aynı secildi. , convert integer part 
		fmp<=fif-(DeltaF/2.0)+(DeltaF/tm)*t;
		-- phi_t = fmp'nin t'ye gore integrali
		phi_t<= 2.0*math_pi * ( (fif-(DeltaF/2.0))*t + (DeltaF/tm)*(t*t/2.0) );
		-- vin1p <= 1.25*cos(2.0*math_pi*fmp*t);
		if NoiseState=0 then
			vin1p <= Amp_signal*cos(phi_t);
		elsif NoiseState=1 then
			vin1p <= Amp_signal*cos(phi_t);
		elsif NoiseState=2 then
			vin1p <= Amp_signal*cos(phi_t)+noise_real;
		elsif NoiseState=3 then
			vin1p <= Amp_signal*cos(phi_t)+noise_real;
		else--if NoiseState=3 then
			vin1p <= noise_real;--Amp_signal*cos(phi_t)+noise_real;
		end if;
		vin2p <= Amp_signal*cos(2.0*math_pi*fmp*t);--sil : Sadece fmp optimizasyonda silinmesin diye tanımlandı
		wait for t_wave_calc_t;
		t <= t + t_wave_calc_r;
		if t>=tm then
			if ramp_no<6 then
				ramp_no:=ramp_no+1;
				t<=0.0;
			else
				wait;
			end if;
			if ramp_no<4 then
				--NoiseState:=NoiseState+1;
				NoiseState:=0;
			end if;
		end if;
	end process;

--	-- P1 kodu: M_noofphases=8, cpp=4 ve fif=10.0e+6 icin yaklasik 25.6us lik bir yukari rampa olusuyor.
--	P1_code: process
--		variable time_for_cpp_var :  	real:=0.0; --time_for_cpp variable degil de signal yapildiginda araya "wait for" koymak gerekiyor. Yoksa loop donuyor.
--		variable cos_angle_var :  	real:=0.0;
--		variable ramp_no:natural:=1;
--	begin
--- 		if rst_to_tb /= '1' then 
--- 			wait until rst_to_tb = '1'; -- top module icindeki reset aktif degilse analog sinyal uretimi baslayacak
--- 		end if;
--		for index_j in 1 to M_noofphases loop -- ust dongu i mi j mi?
--			--report "The value of 'index_j' is " & integer'image(index_j);
--			for index_i in 1 to M_noofphases loop
--				phi_ij <= ((-math_pi)/real(M_noofphases))*(real(M_noofphases)-(2.0*real(index_j)-1.0))*((real(index_j)-1.0)*real(M_noofphases)+(real(index_i)-1.0));
--				t<=0.0;--Taboada'nin Matlab kodunda buna karsilik bir sifirlama var
--				time_for_cpp_var := 0.0;
--				--report "The value of 'index_i' is " & integer'image(index_i);
--				while time_for_cpp_var < time_for_cpp_max loop
--					cos_angle_var := 2.0*math_pi*fif*t + phi_ij;
--					cos_angle_var := cos_angle_var - (real(integer(cos_angle_var/(2.0*math_pi)))*(2.0*math_pi));-- Burasi Modelsim'de "Error: XLOCAL <= 0.0 after reduction in COS(X)" olusmasin diye eklendi.
--					cos_angle <= cos_angle_var;--Bu atama bir sonraki process girisinde (vsim -1ps) gerceklesiyor. Yani bu dongude eski deger gecerli.
--					--report "cos_angle=" & real'image(cos_angle) & "cos_angle_var=" & real'image(cos_angle_var);
--					--I_signal<=Amp_signal*cos(2.0*math_pi*fif*t + phi_ij);
--					I_signal<=Amp_signal*cos(cos_angle);
--					wait for t_wave_calc_t;
--					t <= t + t_wave_calc_r;
--					time_for_cpp_var := time_for_cpp_var + t_wave_calc_r;
--				end loop;
--			end loop;
--		end loop;
--		if ramp_no<3 then
--			ramp_no:=ramp_no+1;
--			--t<=0.0;
--		else
--			t<=tm;--Aslında gereksiz ama Modelsim optimizasyon yaparken tm silinizyor ve wave.do icinde yer aldıgından hata veriyordu.
--			wait;
--		end if;
--	end process;
--	vin1p <= I_signal;
--	vin2p <= 0.0;
	
	--Bulunan LPI parametreleri filtreleniyor
	process (clk_ext_slow)
	begin
		if rising_edge(clk_ext_slow) then
--			if LPI_Parameters_ready_top ='1' then
--				adc_sample_cnt_max_for_nextFFT_SRload_vio <=to_unsigned(32,fft_log2N_bitwidth-1);
--			end if;
			if LPI_Parameters_ready_top ='1' then
				HM_MaxMax_theta_top_latched<=HM_MaxMax_theta_top;
				Fc_center_freq_kHz_top_latched<=Fc_center_freq_kHz_top;
				BW_BandWidth_kHz_top_latched<=BW_BandWidth_kHz_top;
				Tm_Modulation_Time_pSec_top_latched<=Tm_Modulation_Time_pSec_top;
				Add_NewParams<='1';
			else
				Add_NewParams<='0';
			end if;
			if Add_NewParams ='1' then
				HM_MaxMax_theta_top_Sum<=HM_MaxMax_theta_top_Sum+to_signed(HM_MaxMax_theta_top_latched,8);
				Fc_center_freq_kHz_top_Sum<=Fc_center_freq_kHz_top_Sum+Fc_center_freq_kHz_top_latched;
				BW_BandWidth_kHz_top_Sum<=BW_BandWidth_kHz_top_Sum+BW_BandWidth_kHz_top_latched;
				Tm_Modulation_Time_pSec_top_Sum<=Tm_Modulation_Time_pSec_top_Sum+Tm_Modulation_Time_pSec_top_latched;
				Adding_NewParams_done<='1';
			else
				Adding_NewParams_done<='0';
			end if;
			if Adding_NewParams_done ='1' then
				HM_MaxMax_theta_top_Sum<=HM_MaxMax_theta_top_Sum-HM_MaxMax_theta_top_Sum(HM_MaxMax_theta_top_Sum'high downto 4);-- 16 lı avg
				Fc_center_freq_kHz_top_Sum<=Fc_center_freq_kHz_top_Sum-Fc_center_freq_kHz_top_Sum(Fc_center_freq_kHz_top_Sum'high downto 4);-- 16 lı avg
				BW_BandWidth_kHz_top_Sum<=BW_BandWidth_kHz_top_Sum-BW_BandWidth_kHz_top_Sum(BW_BandWidth_kHz_top_Sum'high downto 4);-- 16 lı avg
				Tm_Modulation_Time_pSec_top_Sum<=Tm_Modulation_Time_pSec_top_Sum-Tm_Modulation_Time_pSec_top_Sum(Tm_Modulation_Time_pSec_top_Sum'high downto 4);-- 16 lı avg
			end if;
		end if;
	end process;

   uut: entity work.LPI_WVD_MultiFFT 
	port map(
		clk_ext								=> clk_ext,
		clk_ext_slow						=> clk_ext_slow,
		rst_ext								=> rst_ext,
		FMC150_dv							=> FMC150_dv,
		FMC150_result1						=> FMC150_result1,
		FMC150_result2						=> FMC150_result2,
		FMC150_conv							=> FMC150_conv,
		signal_found_all						=> signal_found_all,
		
		
		HM_MaxMax_theta_top					=> HM_MaxMax_theta_top			,

	
		Fc_center_freq_kHz_top				=> Fc_center_freq_kHz_top		,
		BW_BandWidth_kHz_top					=> BW_BandWidth_kHz_top			,
		Tm_Modulation_Time_pSec_top		=> Tm_Modulation_Time_pSec_top,
		adc_sample_cnt_max_for_nextFFT_SRload_vio => adc_sample_cnt_max_for_nextFFT_SRload_vio,
		detection_threshold_after_HT_vio => detection_threshold_after_HT_vio,
		

		
		LPI_Parameters_ready_top			=> LPI_Parameters_ready_top
-- 		rst_to_tb							=> rst_to_tb
	);
	   
	adc: entity work.FMC150 
	port map (
		FMC150_ch1p 						=> vin1p,
		FMC150_ch1n 						=> 0.0,
		FMC150_ch2p 						=> vin2p,
		FMC150_ch2n 						=> 0.0,
		FMC150_conv							=> FMC150_conv,
		FMC150_dv							=> FMC150_dv,
		FMC150_result1						=> FMC150_result1,
		FMC150_result2						=> FMC150_result2
	);
	
end;