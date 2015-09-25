Welcome to the scipy-audio-interface wiki!

This project is created with the intention of exploit the SciPy functionalities with the help of objects. 

## Filters Design
You can specify all parameters based on SciPy functions in the constructor.

    sampling_fs = 44100
    filters_test = {
        'low': ButterworthLow(order=4, start=2000, fs=sampling_fs),
        'mid': ButterworthBandPass(order=8, start=2000, end=10000, fs=sampling_fs),
        'high': ButterworthHigh(order=4, end=10000, fs=sampling_fs)
    }

## Filter Bank
This class accept the filters in dictionary with key: filter name, value: DigitalFilter obj

    rate, data_audio = wavfile.read('example/small_violino.wav')
    bank = FilterBank(filters_test)
    output = bank.apply_forward_backward(data_audio)
    for value in output.values():
        plot_result(value)