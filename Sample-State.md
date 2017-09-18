{

  entities: {

    projects: {

      // All projects with type 'project' that currentUser belongs to

      5: {

        id: 5,

        name: 'Project 5',

        description: 'Development of SDF130 antibody',

        teamMembers: [3,4,9,12]

        task: [1,3]

        subtask: [2,5]

      },

    },

    users: {

      1:{

        id: 1,

        name: 'Fake Name',

        avatar_url: 'img/....'

      },

      2:{

        id: 2,

        name: 'Fake Name',

        avatar_url: 'img/....'

      },

      3:{

        id: 3,

        name: 'Fake Name',

        avatar_url: 'img/....'

      },

      5:{

        id: 5,

        name: 'Fake Name',

        avatar_url: 'img/....'

      },

      10:{

        id: 10,

        name: 'Fake Name',

        avatar_url: 'img/....'

      },

    }

    task: {

      3: {

        id: 3,

        title: 'SDF058 experiment closeout',

        subtasks:[1,2]

      },

      5: {

        id: 5,

        title: 'SDF130 experiment preparation and proposal',

        subtasks:[5]

      }

    },

    Subtask: {

      1:{

        id: 1,

        title: 'Sign off materials and cost',

        author_id: '5',

        assignedTo: [8],

        done: 'false'

      },

      2:{

        id: 2,

        title: 'Update SDF058 data packet',

        author_id: '5',

        assignedTo: [3],

        done: 'true'

      },

      5:{

        id: 5,

        title: 'Check in with protein prep',

        author_id: 10,

        assignedTo: [1],

        done: 'false'

      },

      7:{

        id: 7,

        title: 'Prepare Tuesday presentation',

        author_id: 10,

        assignedTo: [5],

        done: 'false'

      },

    }

  },



  session: {

    currentUser: {

      id: 2,

      name: 'Bobby Joe',

      email: 'email@email.com'

    }

  }

}