#define F_CPU 14745600UL

#include <stdio.h>
#include <stdint.h>
#include <avr/io.h>
#include <avr/interrupt.h>
#include <util/delay.h>

#define DIG1 0
#define DIG2 1
#define DIG3 2
#define DIG4 3

volatile uint8_t digits[4]={7, 2, 9, 0};
volatile uint8_t currentDigit=0; // which digit
volatile uint8_t overflowCounter = 0;
volatile uint16_t prevEdge = 0;
volatile uint16_t diff = 0;
 
static const uint8_t digitMap[10] = { // common cathode => active-high
    0x3F,  // 0
    0x06,  // 1
    0x5B,  // 2
    0x4F,  // 3
    0x66,  // 4
    0x6D,  // 5
    0x7D,  // 6
    0x07,  // 7
    0x7F,  // 8
    0x6F   // 9
};

void init_digits(void) { // initialize the port lines 
    DDRB=0xFF; // LEDs=outputs
    DDRA=0x0F;
    PORTB=0x0;
    PORTA=0x0; 
}   

void display_digit(unsigned int digit) { // display the digit given as parameter 
    PORTB=digitMap[digit]; // segment
} 

void clear_digits(void) { // clear the digits on the module
    PORTB=0x0;
} 

ISR(TIMER1_COMPA_vect) { 
    PORTA &= ~(0x0F); //turn off all digits
    clear_digits();
    
    display_digit(digits[currentDigit]);
    PORTA |= 1<<currentDigit; // CC pins
    
    currentDigit=(currentDigit+1)%4;
    overflowCounter++;
}

ISR(TIMER1_CAPT_vect) {
    diff = (230*overflowCounter + ICR1) - prevEdge; // difference between two timestamps, measured in ticks, 230 -> OCR1A
    prevEdge = ICR1;    // ICR1 stores the timer value at the moment the input capture event happens
    overflowCounter = 0;
}

void init_adc() {
    ADMUX = 4 | (1<<REFS0); //1000100
    ADCSRA = 1 << ADEN;
    ADCSRA |= 7;
}

uint16_t read_adc() {
    ADCSRA |= 1<<ADSC;

    while((ADCSRA & (1<<ADSC)) != 0);

    uint16_t res = ADC;

    return res;
}

void set_pwm(uint8_t value) {
    OCR2 = value;  // OCR2 determines the duty cycle, use PB7
}

void init_pwm() {
    TCCR2 = ((1<<WGM20) | (1<<WGM21));   // Fast PWM
    TCCR2 |= (1<<CS22);    // use /64 prescaler
    TCCR2 |= (1<<COM21);  // give result on pin (non-inverting PWM mode, output)
    // in Fast PWM non-inverting mode, the output is set HIGH at the beginning of a cycle and goes LOW when the timer reaches the compare value(OCR2)
}

int main() {
    init_digits();
    init_adc();
    init_pwm();

    DDRD = (1<<PD7);  // LED output
    DDRD &= ~(1<<PD6); 
    PORTD |= (1<<PD6); // pull up resistor for tachometer output (open-collector)
    
    TCCR1A = 0; // disable output pins
    TCCR1B = (1<<WGM12); // CTC mode

    OCR1A = 229; //1ms interrupt

    TIMSK |= (1<<OCIE1A) | (1<<TICIE1); // enable interrupt when timer reaches OCR1A, and also on input capture (on falling edge)
    TCCR1B |= (1<<CS11) | (1<<CS10); // 00000011 corresponds to /64

    sei(); // set global interrupt enable

    while(1) {
        // use the atomic value
        uint16_t valADC = read_adc();
        cli();     // clear global interrupt enable
        uint16_t val = diff;
        sei();

        float period = ((float)val/230)/1000;   // ms -> seconds 
        uint16_t rpm = (1/period)*60/2;  // 2 periods = 1 rotation 
        // fan generates two tachometer pulses per revolution

        uint8_t newVal = (valADC >> 2); // lose last 2 bits when converting from 10bit (the ADC 10bit value) to 8bit (the timer2 8bit PWM value)
        set_pwm(newVal);

        unsigned int dig3=rpm%10;
        unsigned int dig2=rpm/10%10;
        unsigned int dig1=rpm/100%10;
        unsigned int dig0=rpm/1000;

        digits[0]=dig0;
        digits[1]=dig1;
        digits[2]=dig2;
        digits[3]=dig3;
    }
}
