# Payload V3 Color Picker (MVP)

I have seen almost no quick documentation on how to properly add a simple color picker so I am just going to drop the code I made to help the community. I will not maintain this file. This is just what works on my current version: `3.47.0`.

Three quick, easy files.


## ColorPicker.tsx 
File path: `(payload)/admin/components/ColorPicker.tsx`

```
'use client'

import React from 'react'
import { useField } from '@payloadcms/ui'
import type { TextFieldClientComponent } from 'payload'

export const ColorPicker: TextFieldClientComponent = (props) => {
  const { path } = props

  const { value, setValue } = useField<string>({ path })

  const color =
    typeof value === 'string' && value.startsWith('#')
      ? value
      : '#ffffff'

  return (
    <div style={{ display: 'flex', gap: '0.75rem', alignItems: 'center' }}>
      <input
        type="color"
        value={color}
        onChange={(e) => setValue(e.target.value)}
      />

      <input
        type="text"
        value={value || ''}
        onChange={(e) => setValue(e.target.value)}
        placeholder="#ffffff"
      />
    </div>
  )
}
```


## Color.tsx 
File path: `(payload)/fields/Color.tsx`

```
import type { Field } from 'payload'

export const Color: Field = {
  name: 'color',
  type: 'text',
  required: true,
  admin: {
    components: {
      Field: {
        path: 'src/app/(payload)/admin/components/ColorPicker#ColorPicker', // Your path may be different.
      },
    },
  },
}
```

## How to use in a collection:
Example file path: `(payload)/collections/projects.ts`

```
import type { CollectionConfig } from 'payload'
import { Color } from '../fields/Color'

export const Projects: CollectionConfig = {
  slug: 'projects',
  fields: [
    {
      name: 'title',
      type: 'text',
      required: true,
    },

    {
      ...Color,
      name: 'primaryColor',
      admin: {
        position: 'sidebar',
      },
    },

    {
      name: 'textMode',
      type: 'select',
      defaultValue: 'light',
      options: [
        { label: 'Light Text', value: 'light' },
        { label: 'Dark Text', value: 'dark' },
      ],
    },
  ],
}
```

Be sure to always run: `pnpm run generate:importmap` before starting your payload server.
