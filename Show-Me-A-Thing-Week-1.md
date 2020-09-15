 
#include "stm32f0xx.h"
#include "stm32f0_discovery.h"
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

bool isPushButtonDown {

	if(GPIOC->IDR == (1<<16)){
		return true;
	}
	
	return false;
}

int main(void){

	//Enable CLK to PORT C
	RCC->AHBENR |= RCC_AHBENR_GPIOCEN;
	
	//Enable Port C, Pin B to Digital Output (01)
	//Enable Port C, Pin 0 to Input Mode (Default)
	GPIOC->MODER |= (1<<16);


	bool isPinHigh = 0;
	while (1) {
		
		if(!isPinHigh) {
			GPIOC->ODR |= (1<<8); // GPIOC_PIN8 High
			delay(10000); //in milliseconds
			isPinHigh = true;

		} else {
			GPIOC->ODR = 0; //All GPIO_PUN# Low
			isPinHigh = false;
		}
		
		if(isPushButtonDown()) {
			delay(1000); //in milliseconds
		}
  
	}

}

