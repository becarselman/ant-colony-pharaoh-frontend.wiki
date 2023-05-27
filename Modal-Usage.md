```
    const [isOpen, setIsOpen] = useState(false);

    const openModal = () => {
        setIsOpen(true)
    }

    const closeModal = () => {
        setIsOpen(false)
    }
    
    return (
    <>
      <button onClick={openModal}>
        Click to Open Modal
      </button>

      <Modal handleClose={closeModal} isOpen={isOpen} items = { <<< ARRAY_OF_OBJECT >>> } />
    </>
    )
```

**Example of array of objects that is passed to modal:**

```
  const employees = [
    {
      input: true,
      type: "text",
      placeholder: "Name and Surname",
      value: "",
      id: "name-surname",
      name: "name-surname",
      labelText: "Name and Surname: "
    },
    {
      dropdown: true,
      value: [
        "HR",
        "QA",
        "Backend",
        "Frontend",
        "DevOps"
      ],
      id: "department",
      name: "department",
      labelText: "Department: ",
    },
    ...
  ]
```

ModalItem component is the place where each row (form field) in modal form will be defined for DOM. 