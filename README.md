# outside-click-tracker
```jsx
 const editAboutmodal = useRef(null);

 useEffect(() => {
        const handleClickOutside = (event) => {
            if (editAboutmodal.current && !editAboutmodal.current.contains(event.target)) {
                handleEditAboutPopup(); // Close function call,like chng value on usestate
                console.log(editAboutmodal.current)
                console.log(!editAboutmodal.current.contains(event.target)) //!True mean outside
            }
        }

        document.addEventListener("mousedown", handleClickOutside)

        return () => {
            document.removeEventListener("mousedown", handleClickOutside) // Clean up event listener
        }
    }, [handleEditAboutPopup])

 ref={editAboutmodal}    //Place which div you are tracking
