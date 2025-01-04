if (listnedGroups.find(item => item.chatid == "-1002164115278")?.threads.includes(threadMessage.id)) {
                    return parseFinderMessage(message?.text)
                }
            }
        } catch (error) {
            console.error("Error fetching original message:", error);
