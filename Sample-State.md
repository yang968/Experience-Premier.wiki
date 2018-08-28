```
{
  entities: {
    company: { (Send/Receive when /register, /login, /overview)
      id: '...',
      name: '...'
    },
    industry: { (Send/Receive when /register, /login, /overview)
      id: '...',
      name: '...'
    },
    tokens: { (Send/Receive when /register, /login, /overview)
      speechToken: '...',
      languageToken: '...'
    },
    employees: {  (Send/Receive when /register, /login, /overview, Edit/Delete a subordinate)
      'id of subordinate': {
        email: '...',
        firstName: '...',
        lastName: '...'
      }
    },
    tasks: {  (Send/Receive when /register, /login, /overview, Add/Delete a task)
      'id of task': {
        user: '...', (id of user)
        transcript: '...',
        date: '...',
        results: '...'
      }
    }
  },
  session: {
    currentUser: { (Send/Receive when /register, /login, /overview)
      token: '...',
      id: '...',
      email: '...',
      firstName: '...',
      lastName: '...',
      subordinates: ['...', '...', ...] (Array of IDs, Update when a subordinate is edited/deleted),
      tasks: ['...', '...', ...] (Array of IDs, Update when a task is added/deleted)
    }
  },
  errors: ['...', '...', ...] (Array of Errors. Updated anytime)
}
```