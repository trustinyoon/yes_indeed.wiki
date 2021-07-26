```{
  entities: {
    users: {
      1: {
        id: 1,
        email: "me@gmail.com",
        employer: false,
        job_ids: [1, 2, 3, 4, 5]
        password_digest: "password",
        session_token: "longstring",
        created_at: "03/25/2015",
        updated_at: "03/25/2015"
      }
    },
    jobs: {
      1: {
        id: 1,
        title: "React Frontend Engineer",
        company: "Roblox",
        employer_id: 2,
        applicant_ids: [1, 2, 3, 4, 5],
        description: "Looking for a great React Frontend Engineer!",
        apply_url: "roblox.com/careers",
        featured: true,
        location: "Mountain View",
        remote_ok: true,
        salary: "140k-150k",
        tenure: "Full-time",
        role: "Junior",
        tech: ["React", "Redux", "Javascript", "HTML", "CSS"],
        industry: "Gaming",
        company_size: 1000,
        created_at: "03/25/2015"
      }
    }
  },

  session: {
    currentUser: 1
  },

  ui: {
    modalOpen: true
  },

  errors: {
    userErrors: [],
    sessionErrors: [],
    postErrors: []
  }
}