## Description

React component to build form fields from a `.json` configuration object.

## Basic Usage

To use this component do this:

```js
import { DynamicForm } from "@mabesi/react-components";
```

In your page include a variable with the configuration params, like this:

```js
const formData = [
  {
    id: 'nameField',
    name: 'name',
    label: 'Nome',
    type: 'text',
    className: 'custom-input',
  },
  {
    id: 'bioField',
    name: 'bio',
    label: 'Biografia',
    type: 'textarea',
    className: 'custom-textarea',
  },
  {
    id: 'avatarField',
    name: 'avatar',
    label: 'Avatar',
    type: 'file',
    className: 'custom-file-input',
  },
  // ... other fields
];
```
## Form Fields



## Example Page Component

See a complete example of a page that use this component.

```js
import React from 'react';
import DynamicForm from './DynamicForm'; // Certifique-se de ajustar o caminho correto

const ExampleForm = () => {
  const formData = [
    {
      id: 'nameField',
      name: 'name',
      label: 'Nome',
      type: 'text',
      className: 'custom-input',
    },
    {
      id: 'emailField',
      name: 'email',
      label: 'E-mail',
      type: 'email',
      className: 'custom-input',
    },
    {
      id: 'passwordField',
      name: 'password',
      label: 'Senha',
      type: 'password',
      className: 'custom-input',
    },
    {
      id: 'bioField',
      name: 'bio',
      label: 'Biografia',
      type: 'textarea',
      className: 'custom-textarea',
    },
    {
      id: 'genderField',
      name: 'gender',
      label: 'Gênero',
      type: 'radio',
      options: ['Masculino', 'Feminino', 'Outro'],
      className: 'gender-radio-group',
    },
    {
      id: 'colorsField',
      name: 'colors',
      label: 'Cores Favoritas',
      type: 'checkbox',
      options: ['Vermelho', 'Verde', 'Azul'],
      className: 'colors-checkbox-group',
    },
    {
      id: 'countryField',
      name: 'country',
      label: 'País',
      type: 'select',
      options: ['Brasil', 'Estados Unidos', 'França'],
      className: 'country-select',
    },
    {
      id: 'avatarField',
      name: 'avatar',
      label: 'Avatar',
      type: 'file',
      className: 'avatar-upload',
    },
  ];

  const handleSubmit = (values) => {
    console.log('Valores do formulário:', values);
    // Aqui você pode enviar os valores para o servidor ou realizar outras ações
  };

  const handleCancel = () => {
    console.log('Formulário cancelado');
  };

  return (
    <div>
      <h1>Exemplo de Formulário Dinâmico</h1>
      <DynamicForm formData={formData} onSubmit={handleSubmit} onCancel={handleCancel} />
    </div>
  );
};

export default ExampleForm;
```