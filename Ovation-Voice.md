Use `tools/speech_conversation.py` to talk to a bot. The implementation works as follows:

1) It listens all the time (passive_listen) and after a significant difference in volume is detected (>= 10dB)
2) it evaluates what has been said and searches for its `keyword`
3) if `keyword` is found you will hear `greeting`
4) and whatever you say in the next `timeout` to `timeout`*2 seconds will be transcribed again.
5) With the `transcription` in your hand, feel free to do what you want by implementing the `act()` method.

After acting, the exemplary implementation waits for its keyword again, i.e. goes back to 1)  
Of course, you could easily change the implementation to loop over 4)-5) if you like


### Configuration options:

`volume_normalization` - depends on the microphone. Optimal value tbd. 0.5 should work.  
`keyword` - keyword to activate the recording  
`language` - "en" / "de" / ...  
`greeting` - Answer after keyword has been detected