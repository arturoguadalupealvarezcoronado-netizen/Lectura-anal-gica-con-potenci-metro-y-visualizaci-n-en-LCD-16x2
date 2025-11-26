# Lectura-anal-gica-con-potenci-metro-y-visualizaci-n-en-LCD-16x2
Aquí está el código del LCD
#include <xc.h>
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#define _XTAL_FREQ 4000000      // Frecuencia del oscilador (4 MHz)

// Definir pines del LCD
#define RS PORTBbits.RB6
#define EN PORTBbits.RB7

//----------------------------------------------------
//   FUNCIONES LCD
//----------------------------------------------------
void lcdCommand(unsigned char cmd){
    RS = 0;
    PORTD = cmd;
    EN = 1;
    __delay_us(200);
    EN = 0;
    __delay_ms(2);
}

void lcdSendDataByte(unsigned char data){
    RS = 1;
    PORTD = data;
    EN = 1;
    __delay_us(200);
    EN = 0;
    __delay_ms(2);
}

void lcd_init(){
    __delay_ms(20);

    lcdCommand(0x38); // Modo 8 bits, 2 líneas, 5x7
    lcdCommand(0x0C); // Display ON, cursor OFF
    lcdCommand(0x06); // Auto-incremento
    lcdCommand(0x01); // Clear display
    __delay_ms(2);
}

// Enviar una cadena
void lcdSendString(char *str){
    while (*str){
        lcdSendDataByte(*str++);
    }
}

//----------------------------------------------------
//   ADC para AN0 (RA0)
//----------------------------------------------------
void adc_init(){
    TRISA = 0b00000001; // RA0 entrada
    ADCON1 = 0b11001110; // AN0 analógico, Vref=VDD, PORTA justificado a la derecha
    ADCON0 = 0b10000001; // Canal 0, ADC encendido
    __delay_us(20);
}

unsigned int adc_read_an0(void){
    __delay_us(5);
    GO_nDONE = 1;
    while(GO_nDONE);
    return ((unsigned int)ADRESH << 8) | ADRESL;
}

//----------------------------------------------------
//   PROGRAMA PRINCIPAL
//----------------------------------------------------
void main(void){
    // Configurar puertos
    TRISD = 0x00;  // LCD datos
    TRISB = 0x00;  // Pines RS y EN

    PORTD = 0x00;
    PORTB = 0x00;

    lcd_init();
    adc_init();

    char buffer[16];
    uint16_t prev_mv = 0xFFFF;

    while(1){
        uint16_t raw = adc_read_an0();
        uint16_t mV  = (uint32_t)raw * 5000UL / 1023UL;  

        if(mV != prev_mv){
            // Línea 1
            lcdCommand(0x80);
            sprintf(buffer, "RAW:%4u", raw);
            lcdSendString(buffer);

            // Línea 2
            lcdCommand(0xC0);
            sprintf(buffer, "mV:%4u", mV);
            lcdSendString(buffer);

            prev_mv = mV;
        }

        __delay_ms(50);
    }
}
