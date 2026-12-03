import streamlit as st

st.title("🎧 FORREST FRANK MOOD PICKER 🎧")

mood = st.text_input("What's your mood today?")

if mood:
    clean_mood = mood.strip().lower()

    if clean_mood == "happy":
        st.success("Try: 'Your Way's Better' or 'Heaven On This Earth' 🎵")
    elif clean_mood == "sad":
        st.info("Try: 'In The Room' or 'Through The Night' 🎵")
    elif clean_mood == "chill":
        st.info("Try: 'Lift My Hands' or 'Fly Away' 🎵")
    elif clean_mood == "energetic":
        st.success("Try: 'Never Get Used To This' or 'God Is Good' 🎵")
    elif clean_mood == "stressed":
        st.info("Try: 'No Longer Bound' or 'Sunrise' 🎵")
    else:
        st.warning("Uhmm... I don't have a song for that mood yet😭")
